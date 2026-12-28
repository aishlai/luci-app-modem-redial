# Release v1.6.2 / 版本发布说明

## 🇨🇳 中文更新日志 (Changelog in Chinese)

### 🎯 UDP 探测彻底精简：仅探测 `stun.miwifi.com:3478`，移除其余全部目标与协议分支

1. **后端探测脚本精简为单一 STUN 目标**
   - 移除 `223.5.5.5:53`、`119.29.29.29:53`、`180.76.76.76:53`、`114.114.114.114:53`、`ntp.aliyun.com:123` 等全部其他目标。
   - 移除 `probe_single_udp_target()` 中 DNS (53)、NTP (123) 与通用 UDP 分支，固定仅向 `stun.miwifi.com:3478` 发送 RFC 5389 STUN Binding Request 双向探测包。
   - `load_uci_config()`、`run_udp_watchdog()`、`--test-udp` 及冷却占位日志均固定使用 `stun.miwifi.com:3478`，不再读取旧版多目标列表，确保绝对单一探测。

2. **前端界面与配置文件同步精简**
   - 移除 LuCI 界面的「UDP 检测目标列表」动态表单，改为只读展示 `stun.miwifi.com:3478`（固定仅探测 STUN/UDP 3478）。
   - 同步更新实时日志、详细体检弹窗及探测提示文案。
   - 移除默认配置文件中的 `list udp_targets` 项；升级脚本（IPK `postinst` 与 `install.sh`）自动清理旧版残留的 `udp_targets` 配置，同时完整保留光猫地址、账号密码等其余设置。

---

## 🇺🇸 English Changelog

### 🎯 Streamlined UDP Probing: Exclusively Probe `stun.miwifi.com:3478`

1. **Backend Script Simplified to Single STUN Target**
   - Removed all other targets (`223.5.5.5:53`, `119.29.29.29:53`, `180.76.76.76:53`, `114.114.114.114:53`, `ntp.aliyun.com:123`).
   - Removed DNS (53), NTP (123), and generic UDP probe branches; exclusively sends RFC 5389 STUN Binding Requests to `stun.miwifi.com:3478`.
   - `load_uci_config()`, `run_udp_watchdog()`, `--test-udp`, and cooldown placeholder logs strictly target `stun.miwifi.com:3478`.

2. **UI & Config Cleanup**
   - Replaced the editable `udp_targets` DynamicList with a read-only display of `stun.miwifi.com:3478`.
   - Updated live log, diagnostic modal, and probe status messages.
   - Removed `list udp_targets` from default config; upgrade hooks (`postinst` and `install.sh`) remove legacy `udp_targets` entries while preserving all other user settings.

---

### 📦 安装与升级说明 (Installation & Upgrade)

**通过 LuCI 网页后台一键升级 / Web UI In-place Upgrade**:
1. 进入 OpenWrt 后台 -> `网络` -> `光猫重拨助手`；
2. 页面右上角将自动检测到 `v1.6.2` 更新，点击 `🚀 立即一键在线升级` 即可极速完成升级。

**OpenWrt 命令行安装 / Upgrade via SSH**:
```bash
opkg update && opkg install python3
opkg install --force-reinstall luci-app-modem-redial_1.6.2-1_all.ipk
```
