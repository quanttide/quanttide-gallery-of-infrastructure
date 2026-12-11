# 函数计算

provider 这类服务跑在阿里云函数计算 3.0。**先看运行形态再定发布路线**：同一个函数名，可能是「容器镜像」，也可能是「自定义运行时 + 代码包」，两者发布方式完全不同。

## 规则

- 判形态看两个字段：`customContainerConfig` 为 `null` 而 `customRuntimeConfig.port` 有值，就是**代码包 + 自定义运行时**（如 `runtime: custom.debian12`）。此时流水线里「构建镜像推 ACR、函数拉镜像」那一套不成立。
- 代码包更新**不要用 `--code zipFile=<本地路径>`**：CLI 把这个值原样透传给服务端，而服务端要的是 base64，直接报 `400 InvalidArgument: zipFile is invalid`；`@path`、`file://` 同样失败，把 base64 塞进命令行又会撞参数长度上限。走对象存储字段：先 `ossutil cp` 上传 zip，再 `--code ossBucketName=<桶> ossObjectName=<键>`，FC 会自己把包拷进它的代码桶。
- **传文件类参数绝不能用空值试探**。`--code zipFile=`（空值）会被服务端接受并**把函数代码清空**：`codeSize=0`、`codeChecksum=0`，线上立刻 400。要摸 CLI 语义，用只读接口或副本函数，别在生产函数上试写参数。
- **新包结构必须与旧包一致**——入口脚本（`bootstrap` 一类）、`fixtures/` 的层级、二进制文件名与端口都照旧，只换二进制。
- 改之前先 `get-function-code` 把当前包备份到 `/tmp`，它是唯一回滚依据。
- **环境变量、内存、超时、健康检查、端口一律不动**：配置是跑起来的前提，换代码不需要碰它们。
- 环境变量即配置，变量名以服务代码（`internal/config`）为准。文档或任务书里写的名字可能是错的——按代码里的真名传，别反过来改代码迁就文档。
- 函数不在 terraform state 里时，`terraform apply` 不会更新它；要么手工更新，要么先把资源 import 进 state。

## 工作流

### 1. 摸清现状

```bash
aliyun fc get-function --function-name <FUNC> --region cn-hangzhou \
  | jq '{runtime, customContainerConfig, port: .customRuntimeConfig.port, codeSize, lastModifiedTime, env: .environmentVariables}'
```

### 2. 备份代码包

```bash
aliyun fc get-function-code --function-name <FUNC> --region cn-hangzhou \
  > /tmp/<func>-code-backup-$(date +%s).zip
```

### 3. 解包看结构

确认目录层级、入口脚本与 `fixtures/` 位置——新包照这个形状装。

### 4. 交叉编译

```bash
cd src/provider && CGO_ENABLED=0 GOOS=linux GOARCH=amd64 \
  go build -trimpath -ldflags="-s -w" -o <旧包里的二进制名> ./cmd/server
```

### 5. 上传 zip 并更新（走 OSS 字段）

```bash
ossutil cp --region cn-hangzhou /tmp/<func>-new.zip oss://<桶>/deploy/<名>.zip
aliyun fc update-function --function-name <FUNC> --region cn-hangzhou \
  --code ossBucketName=<桶> ossObjectName=deploy/<名>.zip
```

FC 取码后会拷进自己的代码桶，`get-function-code` 返回的 host 换成 `fc-...oss-...aliyuncs.com` 即说明不再依赖你上传的那个对象，可以把它删掉。

### 6. 等更新完成再验证

```bash
aliyun fc get-function --function-name <FUNC> --region cn-hangzhou | jq '{codeSize, lastModifiedTime}'
curl -s https://<域名>/<应用>/healthz
```

## 常见错误

| 现象 | 原因 | 处理 |
|------|------|------|
| 流水线推了镜像，线上代码没变 | 函数是自定义运行时 + 代码包，不吃镜像 | 改走 `update-function --code ossBucketName/ossObjectName`；或把函数迁到镜像方式 |
| `update-function` 报 `400 InvalidArgument: zipFile is invalid` | CLI 把本地路径原样透传，服务端要的是 base64 | 改用 `ossBucketName` + `ossObjectName`，先把 zip 传到桶里 |
| 传 `--code zipFile=`（空值）后线上 400、`codeSize=0` | 空值被接受，函数代码被清空 | 立刻用备份包按 OSS 字段回滚；摸语义别在生产函数上试 |
| 更新后 `/healthz` 不通 | 包结构与旧包不一致，入口脚本或端口对不上 | 用备份包回滚，照旧包形状重装 |
| 服务起来但连不上存储 | 环境变量名按文档写错了 | 以 `internal/config` 里的真名为准 |
| 报 `ImageOptimizingFailed: platform of image is unknown/unknown` | 若走镜像方式，构建默认带 provenance/sbom attestation | 构建时 `provenance: false`、`sbom: false` |
| 同版本重发后版本号没变 | 镜像 tag 复用了同一个串，FC 不重拉 | 用 `<版本>-<短commit>` 不可变 tag |
| `terraform apply` 成功但函数没更新 | 函数资源不在 state 里 | 手工更新，或先 import |

## 回滚基线要留成数字

更新前 `get-function-code` 备份的包里，记下 `codeSize` 与 `codeChecksum`；回滚后按这两个值回读确认复原（例：`3101473` / `9429865053092658685`）。「备份包在 `/tmp`」不算回滚手段，`/tmp` 会被清；真要留就把包放到桶里并写一条回滚命令。

## 与研发自动化案例集的分界

函数与代码包属于基础设施侧的对象，怎么配、怎么判在这里；「谁来触发更新、流水线怎么编排、版本号怎么同步」属研发自动化案例集（`quanttide-devops` 的 `deploy/provider.md`）。
