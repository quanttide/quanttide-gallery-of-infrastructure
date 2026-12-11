# API 网关

线上 `api.quanttide.com` 是阿里云 API 网关共享实例（服务头 `Kaede`），一个分组承载全部应用的前缀路由。网关只认**已声明的「方法 + 路径」**：服务里多出一个方法，网关上不会自动出现，请求根本到不了服务。

## 规则

- **路由按方法逐条建**。同一路径上 GET 有映射、PUT 没有，写请求就返回网关自己的 404：`x-ca-error-code: I404NF`、`message: API not found with PUT /...`、body 为空。
- 三种「404/401」要分清，判错方向就会去改错地方：

  | 响应 | 含义 | 该改哪里 |
  |------|------|----------|
  | 网关头 `I404NF`、body 空 | 网关没有这条方法映射 | 网关上建 API 并发布 |
  | `404 page not found`（Go 默认体） | 请求已到服务，服务路由表里没有这条 | 改服务代码或重新部署 |
  | `401` 且 body 是业务 JSON | 网关已放行，卡在鉴权 | 查身份校验，不是网关问题 |

- 网关配置**不在 terraform state 里**（多数应用只声明 OSS 桶、ACL 与 DNS），改路由只能走 CLI 或控制台，`terraform apply` 不会带上它。
- `create-api` 的坑：带 `--app-code-auth-type DEFAULT` 会被服务端拒（`InvalidappCodeAuthType`），去掉该参数与 `--allow-signature-method` 即可通过。`deploy-api` 的环境参数是 `--stage-name`，不是 `--stage`。
- 新 API 一律以**同路径已有的那条**为模板取定义，只改方法、名称与路径参数，后端服务、VPC 绑定、超时、`ResultType` 原样照抄——自己拼一份配置最容易出的是后端指向不对。

## 工作流

### 1. 定位分组与域名

```bash
aliyun cloudapi describe-api-groups --RegionId cn-hangzhou \
  | jq -r '.ApiGroupAttributes.ApiGroupAttribute[] | [.GroupId, .GroupName, .SubDomain] | @tsv'
```

自定义域名与证书在 `describe-api-group --group-id <ID>` 的 `CustomDomains` 里看。

### 2. 列出该分组的全部 API

```bash
aliyun cloudapi describe-apis --group-id <GROUP_ID> --region cn-hangzhou --page-size 100 \
  | jq -r '.ApiSummarys.ApiSummary[] | [.ApiId, .ApiMethod, .ApiPath, .ApiName, (.DeployedInfos.DeployedInfo[0].DeployedStatus // "未发布")] | @tsv'
```

字段名是 `ApiSummarys.ApiSummary`（不是 `Apis`），方法/路径是 `ApiMethod`/`ApiPath`。只看某应用就按 `ApiPath` 前缀过滤。

### 3. 取模板定义并备份

```bash
aliyun cloudapi describe-api --api-id <TEMPLATE_API_ID> --group-id <GROUP_ID> --region cn-hangzhou \
  > /tmp/gateway-template-$(date +%s).json
```

### 4. 建新方法

```bash
aliyun cloudapi create-api --group-id <GROUP_ID> --region cn-hangzhou \
  --api-name <应用>-<资源>-put \
  --api-method PUT --api-path /<应用>/<资源>/{slug} \
  --result-type JSON --visibility PUBLIC \
  ...(其余后端与服务参数照模板)
```

### 5. 发布并回读

```bash
aliyun cloudapi deploy-api --group-id <GROUP_ID> --api-id <NEW_API_ID> --stage-name RELEASE --region cn-hangzhou
aliyun cloudapi describe-api --api-id <NEW_API_ID> --group-id <GROUP_ID> --region cn-hangzhou | jq '.DeployedInfos'
```

回读到 `DeployedStatus: DEPLOYED` 才算发完。

### 6. 三层 curl 判读

按上表三种响应判定是网关、服务还是鉴权的问题，别拿部署日志当结论。

## 常见错误

| 现象 | 原因 | 处理 |
|------|------|------|
| 写方法返回 `I404NF`、body 为空 | 网关没建该方法的路由 | 以同路径已有 API 为模板 `create-api` + `deploy-api` |
| `create-api` 报 `InvalidappCodeAuthType` | 传了 `--app-code-auth-type DEFAULT` | 去掉该参数与 `--allow-signature-method` |
| `deploy-api` 报参数未知 | 环境参数是 `--stage-name` | 改用 `--stage-name RELEASE` |
| 新 API 建好但仍 404 | 只建了定义没发布 | `deploy-api` 并回读 `DEPLOYED` |
| 代码里加了 `/version` 却查不到 | 网关没映射，且线上可能还是旧构建 | 先补网关映射，再按响应区分是网关还是服务 |
| 想靠 `terraform apply` 改路由 | 网关资源不在 state 里 | 走 CLI 或控制台；要把资源纳入 state，得先手工 import |
