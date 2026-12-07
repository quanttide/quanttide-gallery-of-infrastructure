# CHANGELOG

## [Unreleased]

### Added

- website_bucket_retirement.md：站点存储桶下线判定——查 CDN 回源、桶内对象、发布流水线三处，域名先停再删、桶最后删（qtbusiness-site 下线实证）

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
