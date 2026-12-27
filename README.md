# VeroRun Standard · 官方二进制发行仓

> 本仓库是 VeroRun 的官方发行资产仓库：**只发布编译后的二进制发行包，不包含源代码**。
> 各版本（tag）的交付物均挂在 Releases 下；仓库代码树只保留本 README 与 `VERSION`。

## 发行资产（每个 tag 共 16 项）

| 类别 | 资产 | 说明 |
|---|---|---|
| 平台二进制（2） | `verorun-core-linux-<TAG>.tar.gz`、`verorun-core-windows-<TAG>.zip` | 唯一核心来源，全发行版共用同一份编译产物 |
| 发行版差异层（6） | `verorun-edition-<edition>-<TAG>.tar.gz` | 该版插件源码（按 `plugins.include` 裁剪）+ 配置 + 运行脚本 |
| 服务器版完整性（4） | `verorun-integrity-<edition>-<TAG>.tar.gz` | 服务器版签名完整性清单 |
| 共享资产（4） | `install.sh`、`verorun-guardian.bin`、`release_manifest.json`、`release_manifest.sig` | 安装脚本 / 守护进程 / 发布清单与签名 |

## 发行版（6 个）

| edition | 说明 |
|---|---|
| `standard` | 标准版（零出厂插件，仅 `_base`） |
| `verorun` | 维洛投研 |
| `minipro` | 小程序商城 |
| `omni-service` | 全网智能客服（服务器 + 轻壳） |
| `finance-desktop` | 金融桌面版 |
| `research-desktop` | 科研桌面版 |

## 安装（Linux，制品通道）

```bash
# 1) 下载某个版本的全部资产到本地目录（<TAG> 形如 v0.72.4）
gh release download <TAG> --repo fanjumin/verorun-standard --dir /home/verorun/verorun-release

# 2) 以 Release 制品通道安装（RELEASE_DIR 内有多个 edition overlay 时必须显式指定 VR_EDITION）
sudo env INSTALL_SOURCE=release RELEASE_DIR=/home/verorun/verorun-release VR_EDITION=standard \
  bash /home/verorun/verorun-release/install.sh install
```

## 完整性校验

- `release_manifest.json` + `release_manifest.sig`：Ed25519 签名的发布清单（随 Release 资产由 CI 现场签发）。
- 每个 edition overlay 内的 `.edition.json` 记录该版绑定的两个平台核心归档 SHA-256。

## 相关仓库与文档

- 内核源码：`fanjumin/verorun-code`（私有）
- 桌面端：`fanjumin/verorun-workplace`　移动端：`fanjumin/verorun-mobile`
- 许可：VeroRun Base EULA v1.0

Copyright (c) 2024-2026 VeroRun AI. All rights reserved.
