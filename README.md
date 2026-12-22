# ShowDoc 站点管家（fnshowdoc）

轻量级、**非 Docker**、基于飞牛 fnOS 的多站点 ShowDoc 托管面板。
一个面板管理多个 ShowDoc 文档站：一键创建、自动安装、启停、备份、日志，
每个站点独立端口与独立 SQLite 数据，原生 PHP 运行时（内置或自动下载），资源占用极低。

## 功能特性

- **多站点托管**：每个 ShowDoc 站点独立目录 / 端口 / SQLite 数据库，互不干扰
- **非 Docker**：原生进程级 PHP 运行时（`php -S`），无容器开销，飞牛应用商店风格安装
- **自动安装**：创建站点时调用 ShowDoc 非交互安装接口（`install/non_interactive.php`），开箱即用
- **运行时自举**：优先使用 fpk 内置静态 PHP，其次已下载运行时，最后回退系统 PHP；
  ShowDoc 源码包支持在线下载（GitHub/Gitee）或离线上传
- **安全加固**（对齐官方 Security.md）：
  - 站点路由拒绝访问 `/Sqlite/`、`/Public/Uploads/`、`/server/bin/`（大小写不敏感）
  - 防目录穿越；`Sqlite/deny.php` + `.user.ini` 双重 PHP 层守卫
- **生命周期管理**：启动 / 停止 / 重启 / 删除（入回收站）、日志查看、tar.gz 备份
- **版本更新查询**：一键查询 ShowDoc 官方（GitHub / Gitee，失败回退本地缓存）最新版本，对比模板与各站点当前版本，提示可升级
- **无缝升级（用户数据零丢失）**：站点程序切换到新版 ShowDoc，用户数据（SQLite 数据库 + 上传文件 + 安装状态）原样保留；
  升级前自动备份用户数据、旧程序进回收站可回滚；支持单站点「升级」与「升级全部站点」
- **站点门户与自定义跳转链接**：根路径公开门户页列出运行中的站点，一键跳转；「系统设置」可配置全局门户跳转地址模板（支持 `{name}` / `{port}` / `{title}`，如 `https://docs.example.com/{name}`），单站点也可单独设置 `http(s)://` 跳转链接（优先级更高，用于自定义域名 / 反代地址）
- **下载加速**：系统设置支持 GitHub 代理（`socks5://` / `http://` / `https://`），加速模板与版本查询下载
- **备份与恢复双模式**：整站备份或「仅用户数据」备份（`Sqlite/` + `Public/Uploads/` + `install.lock`）；恢复前自动停站并将旧数据移入回收站
- **fnOS 集成**：`.fpk` 包、桌面入口、安装/配置向导、端口检查、`os_min_version ≥ 1.2.0401`；卸载选择「删除」时清除配置与管理密码

## 架构

```
┌─────────────────────────── fnshowdoc 管理器 (Go 单文件) ───────────────────────────┐
│  管理面板 /ui/  ·  REST API /api/*  ·  门户 /  ·  运行时供给  ·  进程托管       │
└──────────────┬──────────────────────┬──────────────────────┬──────────────────┘
               │                      │                      │
       php -S :8101            php -S :8102            php -S :8103
       sites/team-docs         sites/api-docs          sites/wiki
       (ShowDoc + SQLite)      (ShowDoc + SQLite)      (ShowDoc + SQLite)
```

- 管理器：Go 编写，静态编译，约 8MB，内置 Web UI
- 站点运行时：`php -S 0.0.0.0:<port> -t <site> fnshowdoc_router.php`，每站点一个 PHP 进程
- `fnshowdoc_router.php`：由管理器生成的路由脚本（安全拦截 + 静态直出 + 前端控制器）

## 目录布局

```
fnshowdoc/
├── src/                  # Go 源码（管理器 + 嵌入式 UI）
│   └── web/              # 管理面板与门户页
├── app_src/              # 应用载荷（编译产物、图标、ui/、runtime/）
├── fpk/                  # fnOS 打包骨架（manifest / cmd / wizard）
├── tools/
│   ├── make_icons.py     # 图标生成
│   ├── fetch_runtime.py  # 下载静态 PHP + ShowDoc 源码包
│   ├── pack_fpk.py       # app.tgz / fpk 打包与 manifest checksum 同步
│   ├── sign_fpk.py       # 调用 fnpack 打 META-INF 可信签名并做结构校验
│   └── fnpack.exe        # 飞牛官方 fpk 打包/签名工具
├── build.ps1             # Windows 构建脚本
└── dist/                 # 产物 *.fpk（不入库）
```

运行时数据分为两块：

**用户数据**（飞牛「文件管理 → 应用文件」，`@appshare/fnshowdoc`，可直接浏览）：

```
@appshare/fnshowdoc/
├── sites/<name>/      # 各 ShowDoc 站点（含 SQLite 与上传文件）
├── backups/           # 备份与回收站
└── logs/fnshowdoc.log     # 管理器日志
```

**内部数据**（`@appdata/fnshowdoc`，不对外暴露）：

```
var/
├── config.json        # 管理密码哈希、端口段设置
├── instances.json     # 站点清单
├── cache/showdoc/     # ShowDoc 源码模板
└── runtime/php/       # 运行时下载的 PHP（按架构）
```

> 升级旧版本时会自动把 `var/sites`、`var/backups`、`var/logs` 迁到应用文件目录。

## 构建

前置：Go 1.22+、Python 3 + Pillow（图标）、GNU tar（Git 自带）。

```powershell
# 常规构建（使用已下载的运行时，交叉编译 + 打包 + fnpack 签名）
powershell -ExecutionPolicy Bypass -File build.ps1 -WithRuntime

# 先下载 PHP 8.4.23 静态运行时与 ShowDoc 3.9.11 源码包，再构建
powershell -ExecutionPolicy Bypass -File build.ps1 -FetchRuntime -WithRuntime

# 仅本地调试、跳过签名（不可上架）
powershell -ExecutionPolicy Bypass -File build.ps1 -WithRuntime -NoSign
```

> 签名需要 `tools/fnpack.exe`（飞牛官方打包工具，已随仓库提供）以及本地 `certs/developer.key` / `certs/developer.crt`。**私钥不随仓库分发**，需自行放入 `certs/` 或通过 `fnpack cert` 导入本机证书库。

产物（`platform=all`，单包约 162.71 MB，内含 linux arm64 + x86_64 双架构二进制、内嵌静态 PHP 8.4.23 与 ShowDoc 3.9.11 离线模板）：

| 文件 | 说明 |
|------|------|
| `dist/fnshowdoc_1.0.0_all.fpk` | 全平台离线自包含签名包，安装即用，无需首次联网下载运行时 |

## 应用签名

`sign_fpk.py` 调用 `fnpack build` 给 fpk 打 **META-INF 可信签名**（RSA-SHA256）。飞牛应用中心开发者证书（`certs/developer.key` / `certs/developer.crt`）**不随公开仓库分发**，构建签名时需自行放入 `certs/` 或通过 `fnpack cert` 导入本机证书库（可用 `fnpack cert status` 查看）。

签名产物 `META-INF/{signature.json, checksums.json, developer.crt}`：

- `checksums.json`：fpk 18 个核心文件（app.tgz / cmd/* / config/* / wizard/* / ICON* / manifest）的 SHA256
- `signature.json`：`algorithm=RSA-SHA256`，`certificate_sha256` 为签名证书 DER 的 SHA256

> 签名由 `fnpack build` 一步完成，**签名后不对 fpk 做任何重打包或补文件**（补顶层 `.sc` 会破坏目录条目、权限与 checksums 覆盖，导致应用中心报「格式或签名校验失败」）。`fnshowdoc.sc` 位于 `app.tgz` 内，随安装解出。命令脚本 `cmd/*` 由 fnOS 安装器读取，实际服务由 app.tgz 内二进制启动。

## 安装（fnOS）

1. 应用中心 → 手动安装 → 选择 `fnshowdoc_1.0.0_all.fpk`
2. 安装向导：管理面板端口（默认 8960）、站点端口段（默认 8100-8199）、管理密码
3. 打开桌面入口「ShowDoc 站点管家」，或访问 `http://<NAS-IP>:8960/ui/`

> **可见范围默认「仅管理员」**：`app_src/ui/config` 里 `allUsers: false`，只有管理员账号能在桌面看到并打开入口（管理面板含全部站点的创建/启停/备份/密码等敏感操作，不建议开放给普通用户）。如需对全部用户可见，改为 `true` 后重新打包。

首次使用：
1. 「运行时」页确认 PHP 可用（fpk 内置版已就绪则无需操作）；
   ShowDoc 模板若未内置，点击「下载模板」或上传 `showdoc-x.y.z.tar.gz`
2. 「站点管理」→ 新建站点 → 自动创建 + 安装完成
3. 站点默认管理员账号：`showdoc / 123456`（ShowDoc 官方默认，请登录后修改）

## 常用操作

| 操作 | 说明 |
|------|------|
| 新建站点 | 名称（小写字母/数字/连字符）、标题、语言、端口（可自动分配） |
| 启动/停止/重启 | 站点 PHP 进程管理，管理器重启后自动恢复（auto_start） |
| 安装 | 重跑 ShowDoc 非交互安装（`install/non_interactive.php?lang=zh`） |
| 备份 | 整站备份或「仅用户数据」备份（SQLite + 上传文件 + 安装锁）为 tar.gz |
| 恢复 | 上传备份包，可选整站/仅用户数据模式；恢复前自动停站，旧数据进 `backups/trash/` |
| 链接 | 设置/清除站点自定义跳转链接（`http(s)://`），用于自定义域名或反向代理 |
| 删除 | 停止进程后目录移入 `backups/trash/`（可手动恢复） |

## 版本更新与无缝升级

面板「运行时 → 版本更新」提供 ShowDoc 版本生命周期管理：

| 步骤 | 说明 |
|------|------|
| 检查更新 | 查询 ShowDoc 官方最新版本（GitHub tags API，失败回退 Gitee，再回退本地缓存 `showdoc-tags.json`），与模板 / 各站点当前版本对比 |
| 下载最新版模板 | 仅更新「新建站点」用的程序模板，不影响已有站点 |
| 升级全部站点 / 站点「升级」 | **无缝切换**：把站点程序替换为新版，用户数据原样保留 |

**无缝升级的数据安全机制**（`UpgradeInstance`）：

1. 升级前自动把用户数据（`Sqlite/` + `Public/Uploads/` + `install/install.lock`）打包备份到 `backups/`（失败则中止升级）
2. 停止站点进程，避免 SQLite 写冲突
3. 用户数据暂存到缓存 → 旧站点目录整体移入 `backups/trash/`（可回滚）
4. 以新版本源码重建站点目录，回灌用户数据，重建路由与版本标记
5. 更新实例版本号并按需重启站点

因此 ShowDoc 升级后文档库、附件、登录状态全部延续，无需重新安装或手动迁移数据。旧程序留在回收站，异常时可手动还原。

## 端口规划

| 用途 | 默认端口 |
|------|----------|
| 管理面板 | 8960 |
| ShowDoc 站点 | 8100 - 8199（自动分配） |

## 安全说明

- 管理面板密码存储为 SHA-256(salt+password)，会话 24h 过期
- 站点 PHP 进程监听 `0.0.0.0`，便于局域网直接访问；如需限制请配合防火墙
- ShowDoc 站点遵循官方安全建议：`Sqlite/`、`Public/Uploads/`、`server/bin/` 不可 Web 访问
- 建议在 ShowDoc 站点登录后立即修改默认管理员密码

## 与 Docker 方式对比

| | Docker 版 | fnshowdoc（本方案） |
|---|-----------|----------------|
| 运行方式 | nginx + php-fpm 容器 | 原生 php -S 进程 |
| 内存占用 | 数百 MB 级 | 单站点 ~10-20MB |
| 多站点 | 多容器 | 单面板统一管理 |
| 安装复杂度 | Docker + 镜像拉取 | 一个 fpk |
| 数据隔离 | 卷挂载 | 目录隔离 + 独立 SQLite |

## 开发调试

```bash
# 本地运行（Windows 亦可，站点功能需 PHP）
FNSHOWDOC_PORT=8960 FNSHOWDOC_ADMIN_PASSWORD=dev123456 go run ./src

# 指定数据目录
FNSHOWDOC_PKGVAR=/tmp/fnshowdoc-var FNSHOWDOC_PKGAPP=/path/to/app_src go run ./src
```

## 元信息

| 项 | 值 |
|---|---|
| 开发者 | showdoc |
| 发布者 | 踏雪you坑 |
| 仓库 | https://github.com/xiaozonglong/fnshowdoc |
| 问题反馈 | https://github.com/xiaozonglong/fnshowdoc/issues |

以上元数据已写入 `fpk/manifest`（`maintainer` / `distributor` / `support_url` 等字段），应用中心展示信息与之一致。

版本：v1.0.0 · ShowDoc 模板默认 v3.9.11 · PHP 运行时默认 8.4.23（static-php-cli）
