# CHANGELOG

## [Unreleased]

### Added

- network/gateway.md：API 网关——路由按方法逐条建；`I404NF`、Go 默认 `404 page not found` 与 401 三种响应怎么判（改网关 / 改服务 / 改鉴权）；`create-api` 带 `--app-code-auth-type DEFAULT` 被拒、`deploy-api` 用 `--stage-name`；网关不在 terraform state 里（qtconsult 写接口实测）
- compute/fc.md：函数计算——先判运行形态（`customContainerConfig` 为 null + `customRuntimeConfig.port` 有值即代码包 + 自定义运行时，不吃镜像）；代码包更新要备份、照旧结构重组、交叉编译后 `update-function --code zipFile`；环境变量名以代码为准
- README 重写为索引：定位、与研发自动化案例集（quanttide-devops）的分界（现象写本集、修法写那边并互引）、分类标准（先归层再看对象）
- storage/oss.md：站点存储桶下线（原 `website_bucket_retirement.md` 迁入存储层，内容不变）

### Changed

- 三篇改全称：`network/gateway.md` → `network/api-gateway.md`、`compute/fc.md` → `compute/function-compute.md`、`storage/oss.md` → `storage/object-storage.md`；README、`myst.yml` 与跨仓引用同步
- 站点换 MyST：新增 `myst.yml`（toc 为索引 + 三篇）
- 案例集站点发 GitHub Pages：新增 `.github/workflows/deploy.yml`（推送 main → `myst build --html` → `upload-pages-artifact` → `deploy-pages`），Pages 源设为 Actions（`build_type=workflow`），站址 `https://quanttide.github.io/quanttide-gallery-of-infrastructure/`

### Removed

- 老 Jupyter Book 骨架：`_toc.yml`、`index.md`、`1_example_chapter/`、`_config.yml` 与 `.github/workflows/jupyterbook-publish.yml`——与研发自动化案例集对齐为纯 Markdown 索引仓，站点构建随之下线

### Fixed

- _toc.yml：摘掉指向已删除目录的 2_example_chapter2、3_example_chapter3 两章，`only_build_toc_files: true` 下构建不再报缺文件

### Changed

- 仓库改名随领域规范：仓库名 `*-of-cloud-computing` → `*-of-infrastructure`（gallery、essay 两仓同时由旧资产类型名 usercase、industry-report 对齐），README 与 `_config.yml` 标题同步

## [0.2.0] - 2023-12-15

增加发布流水线；修改部分配置。

## [0.1.1] - 2022-10-10

修复ToC异常。

## [0.1.0] - 2022-09-30

最小可用版本。
