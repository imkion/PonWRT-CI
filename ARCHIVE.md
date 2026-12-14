# 归档分支：IPQ 与 Airoha(PONWRT) 平台

本分支是 `main` 在 2026-12-14（提交 `b3fe67f`）的完整快照，**只读归档，不再接收改动、不再参与定期编译**。

## 为什么存在

`main` 已收窄为只编译两个平台：

- **ZWRT**（ZTE ZX279133，`fxfall/ZWRT` `next`）
- **RTL9617C**（Realtek RTL9617C，`crysister/rtl9617c-immortalwrt` `master`）

下列平台连同其配置、资产与脚本从 `main` 移出，保存在本分支：

| 平台 | 工作流 | 源码 | 说明 |
|---|---|---|---|
| IPQ60XX / IPQ807X | `QCA-ALL.yml` | `VIKINGYFY/immortalwrt` `owrt` | 12M 内核 + 内置 BTF + `honk` |
| IPQ60XX / IPQ807X（NSS） | `LIBWRT-ALL.yml` | `LiBwrt/LibWrt` `25.12-nss` | ECM + nss-drv |
| Airoha AN7581 / AN7583 | `PONWRT-ALL.yml` | `zhoufla/ponwrt` `master` | PON 光猫，nikki 代理 |
| IPQ53XX / IPQ95XX / MediaTek / Rockchip / X86 | 无（仅 `WRT-TEST` 手动） | — | 早已停止定期编译 |

## 除工作流外，本分支独有的资产

- `Config/`：`GENERAL.txt`、`GENERAL-PONWRT.txt`、`HONK.txt` 之外的全部 IPQ/LIBWRT/MediaTek/Rockchip/X86/PONWRT/`TEST.txt` 配置，以及 `IPQ60XX-HONK.txt`、`LIBWRT.txt` 两个 `WRT_EXTRA_CONFIG` 片段
- `Config/IPQ60XX-HONK.txt`：12M 内核 + 内置 BTF + `honk`，附 `3proxy` + `stunnel` 入站
- `DTS/ipq6018-nowifi.dtsi`：WIFI-NO 省内存覆写
- `Files/`：qualcommax 的 PCDN IPv6 放行规则与 conntrack sysctl
- `CustomPackages/luci-app-3proxy`：仅 IPQ60XX-HONK 启用
- `Scripts/Patch.sh`：仅 PONWRT 使用的 `Patches/*.patch` 应用器
- `.github/workflows/WRT-CORE.yml` 中的 `Custom Files`（qualcommax）与 `WRT_EXTRA_CONFIG` 分支
- `Scripts/Settings.sh` 中的 IPQ60XX 12M 内核与 qualcommax WIFI-NO DTS 处理
- `Scripts/Packages.sh` 中的 `VIKINGYFY/packages`（`viking` 条目）、`momo` / `nikki` 与 homeproxy LAN hosts 注入

## 如何恢复某个平台

```bash
git checkout main
git checkout archive/ipq-ponwrt -- .github/workflows/PONWRT-ALL.yml Config/GENERAL-PONWRT.txt Config/PONWRT-AN7581.txt Config/PONWRT-AN7583.txt
git commit -m "restore(ponwrt): 从归档分支恢复 PONWRT-ALL"
```

注意配套改动（`WRT-CORE.yml` 的 `WRT_GENERAL_FILE` 参数、`WRT-TEST.yml` 选项、`Packages.sh` 的代理插件）需一并从本分支取回，否则配置合并会缺文件。

## 分支合并关系

本分支与 `main` 各自独立演进，**不要再合并**。需要历史对比时直接 `git diff main archive/ipq-ponwrt`。
