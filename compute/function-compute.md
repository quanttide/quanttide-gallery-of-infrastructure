# 函数计算

provider 这类服务跑在阿里云函数计算 3.0。**先看运行形态再定发布路线**：同一个函数名，可能是「容器镜像」，也可能是「自定义运行时 + 代码包」，两者发布方式完全不同。

## 规则

- 判形态看两个字段：`customContainerConfig` 为 `null` 而 `customRuntimeConfig.port` 有值，就是**代码包 + 自定义运行时**（如 `runtime: custom.debian12`）。此时流水线里「构建镜像推 ACR、函数拉镜像」那一套不成立。
- 代码包更新用 `update-function --code zipFile=<本地 zip>`。**新包结构必须与旧包一致**——入口脚本（`bootstrap` 一类）、`fixtures/` 的层级、二进制文件名与端口都照旧，只换二进制。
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

### 5. 重组 zip 并更新

```bash
aliyun fc update-function --function-name <FUNC> --region cn-hangzhou \
  --code zipFile=/tmp/<func>-new.zip
```

### 6. 等更新完成再验证

```bash
aliyun fc get-function --function-name <FUNC> --region cn-hangzhou | jq '{codeSize, lastModifiedTime}'
curl -s https://<域名>/<应用>/healthz
```

## 常见错误

| 现象 | 原因 | 处理 |
|------|------|------|
| 流水线推了镜像，线上代码没变 | 函数是自定义运行时 + 代码包，不吃镜像 | 改走 `update-function --code zipFile=...`；或把函数迁到镜像方式 |
| 更新后 `/healthz` 不通 | 包结构与旧包不一致，入口脚本或端口对不上 | 用备份包回滚，照旧包形状重装 |
| 服务起来但连不上存储 | 环境变量名按文档写错了 | 以 `internal/config` 里的真名为准 |
| 报 `ImageOptimizingFailed: platform of image is unknown/unknown` | 若走镜像方式，构建默认带 provenance/sbom attestation | 构建时 `provenance: false`、`sbom: false` |
| 同版本重发后版本号没变 | 镜像 tag 复用了同一个串，FC 不重拉 | 用 `<版本>-<短commit>` 不可变 tag |
| `terraform apply` 成功但函数没更新 | 函数资源不在 state 里 | 手工更新，或先 import |

## 与研发自动化案例集的分界

函数与代码包属于基础设施侧的对象，怎么配、怎么判在这里；「谁来触发更新、流水线怎么编排、版本号怎么同步」属研发自动化案例集（`quanttide-devops` 的 `deploy/provider.md`）。
