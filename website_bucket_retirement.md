# 站点存储桶下线

站点桶的公网入口只有 CDN 私有回源一条。判定一个桶能不能删，对齐三处：CDN 里有没有域名回源它、桶里还有没有对象、全仓还有没有流水线往它发布。三处都不指向它，才是可以删的。

## 规则

- 桶没有 CDN 域名 = 没有出口。哪怕桶里有内容，也只是占位，随时可删。
- 一个域名只回源一个桶。新应用把同一域名写进自己的 `deploy-site.yml` 之后，旧桶要等新桶发布、域名切过去、验 200，再删——先删就是白屏。
- 私有桶靠自定义域名直连 OSS 打不开：DNS 的 CNAME 建了、OSS 桶没登记该域名时，返回 `403 AccessDenied: The bucket you access does not belong to you`。这类桶要么按规范补 CDN，要么连 DNS 一起清掉。
- 删的顺序是域名在前、桶在后：桶删了域名还在，回源直接 `404 NoSuchBucket`。

## 工作流

### 1. 查三处

```bash
# 1) CDN 里哪些域名回源哪个桶
aliyun cdn DescribeUserDomains --PageSize 100 \
  | jq -r '.Domains.PageData[] | [.DomainName, .DomainStatus, .Sources.Source[0].Content] | @tsv'

# 2) 桶里还剩多少对象、最后一次更新
ossutil ls oss://<BUCKET> \
  | awk '$1 ~ /^[0-9]{4}-/{n++; s+=$5; t=$1" "$2; if (t>m) m=t} END {print n" objects, "s" B, last "m}'

# 3) 全仓还有没有流水线往它发布
grep -rn "OSS_BUCKET[A-Z_]*: *<BUCKET>" --include=*.yml .
```

三处结果组合出四种处置：

| CDN 域名 | 桶内对象 | 发布流水线 | 处置 |
|----------|----------|------------|------|
| 有 | 有 | 有 | 在用，不动 |
| 无 | 0 | 无 | 空壳，直接删 |
| 无 | 有 | 无 | 孤儿，确认无业务引用后删 |
| 有，但同域名已被新应用声明 | 有 | 有 | 先建新桶、切域名、验 200，再删旧桶 |

### 2. 下线（qtbusiness-site，2026-12-07）

```bash
aliyun cdn StopCdnDomain --DomainName business.quanttide.com
aliyun cdn DeleteCdnDomain --DomainName business.quanttide.com
aliyun alidns DeleteDomainRecord --RecordId <RECORDID>
ossutil rm oss://qtbusiness-site -b -f -r
```

每步都复查：域名 `DomainStatus` 从 online 转 offline 再消失，`dig +short business.quanttide.com` 不再返回 CNAME，`ossutil stat oss://qtbusiness-site` 返回 `NoSuchBucket`。

这个桶当时已经两头落空：域名 `business.quanttide.com` 在 CDN 上的回源是它，可同一域名已被 qtcloud-business 的 `deploy-site.yml` 声明给 `qtcloud-business-site`；它用的 `*.quanttide.com` 泛证书 2026-11-04 过期，HTTPS 本来就打不开。域名与桶一并下线，桶内 9 个对象（`index.html`、`assets/`、`services/` 三个深链页）都是可重建的构建产物。

## 常见错误

| 现象 | 原因 | 处理 |
|------|------|------|
| `DeleteCdnDomain` 报错 | 域名还在 online | 先 `StopCdnDomain`，转 offline 后再删 |
| 访问站点 403 `The bucket you access does not belong to you` | DNS 直连 OSS，但 OSS 桶没登记这个自定义域名 | 按规范改走 CDN 私有回源；或连 DNS 一起清掉 |
| 域名还在，回源 404 `NoSuchBucket` | 删桶前没删域名 | 顺序反过来：域名先停再删，桶最后删 |
| 桶删了，下次推 tag 又出现 | 仓库里的 `deploy-site.yml` 还指着它 | 同步删掉这条流水线，否则下次发布把桶建回来 |
