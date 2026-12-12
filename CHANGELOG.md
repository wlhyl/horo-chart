# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.0] - 2026-12-13

### Added

- storage-api 支持通过 `storageApi.nominatimUserAgent` 配置环境变量 `NOMINATIM_USER_AGENT`（地名搜索接口请求 Nominatim 时的 User-Agent，默认 HoroMap）

## [0.1.1]

### Fixed

- 修复备份 CronJob 不删除旧备份的问题

## [0.1.0]

### Added

- Horo 的 Helm chart：api、storage-api、ui、storage-ui（可选）服务及数据库备份 CronJob
- init 容器下载星历表文件、恒星文件与闰秒文件
- Ingress、ConfigMap（log4rs）等部署配置
