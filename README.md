# 量潮基础设施案例集

收基础设施侧对象的操作经验：网络（API 网关、DNS、证书）、计算（函数计算）、存储（对象存储与 CDN）。讲的是「平台侧有什么、怎么配、怎么判」。

## 与研发自动化案例集的分界

同一条故障常跨两边：**现象写这里，修法写到自动化那边并互相引用**。分界是——这里管平台对象本身（网关有没有这条映射、函数是代码包还是镜像、桶还有没有出口）；研发自动化案例集（`quanttide-devops/docs/gallery`）管流水线怎么跑、什么时候触发、版本与制品怎么对齐。

举例：写接口在线上返回 `I404NF`，是本集 `network/api-gateway.md` 的事；「流水线里没有 provider 的发布、tag 打了不触发」是自动化那边的事。

## 分类标准

先归层，再看对象：`network/`、`compute/`、`storage/`。文件名只写对象，不重复动作。每条写成完整文章——流程性内容写成工作流，单点经验展开为「现象 → 原因 → 处理」。

## 目录

### 网络

- [api-gateway.md](network/api-gateway.md)：API 网关——路由按方法逐条建；`I404NF`、Go 默认 404 与 401 三种响应怎么判；`create-api`/`deploy-api` 参数坑；网关不在 terraform state 里。

### 计算

- [function-compute.md](compute/function-compute.md)：函数计算——先判运行形态（代码包 + 自定义运行时 vs 容器镜像）；代码包更新的备份、结构与交叉编译；环境变量名以代码为准。

### 存储

- [object-storage.md](storage/object-storage.md)：站点存储桶下线——CDN 回源、桶内对象、发布流水线三处对齐才判能删；删的顺序域名在前桶在后。

## 单一事实源

物料规格、账号与配额的正本在各域 profile 与 library，本集只收流程与经验，不复制规格。
