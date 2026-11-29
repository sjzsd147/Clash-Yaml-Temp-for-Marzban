# Clash YAML Template for Marzban

专为 [Marzban](https://github.com/Gozargah/Marzban) 面板打造的专业 Clash 订阅配置模板。基于业内顶级的 [blackmatrix7 规则库](https://github.com/blackmatrix7/ios_rule_script)，为您和您的用户提供开箱即用、丝滑流畅的网络分流体验。

> **内核要求**：本模板使用了 `geodata-mode`、`GEOSITE`、`RULE-SET,...,no-resolve`、`rule-providers.*.proxy` 等特性，需要 **Mihomo（Clash.Meta）v1.18+** 内核客户端（如 Clash Verge Rev、FlClash、Clash Meta for Android、OpenClash Meta 等）。

## 📖 一键部署

请通过 SSH 登录到您的 Marzban 服务器，依次执行以下步骤：

1. **下载配置模板**
```bash
mkdir -p /var/lib/marzban/templates/clash
wget -O /var/lib/marzban/templates/clash/default.yml https://raw.githubusercontent.com/sjzsd147/Clash-Yaml-Temp-for-Marzban/main/default.yml
```

2. **修改 Marzban 环境变量**

编辑 `/opt/marzban/.env`，取消注释或更新以下配置项（避免直接 `>>` 重复追加同名键）：
```env
CUSTOM_TEMPLATES_DIRECTORY="/var/lib/marzban/templates/"
CLASH_SUBSCRIPTION_TEMPLATE="clash/default.yml"
# 若面板版本支持并单独区分 Clash Meta 订阅端点，可同时配置：
CLASH_META_SUBSCRIPTION_TEMPLATE="clash/default.yml"
```

3. **重启面板生效**
```bash
marzban restart
```

客户端更新订阅后即可生效。

## 🔒 安全说明

- 模板默认设置 `allow-lan: false` 且 DNS 仅监听 `127.0.0.1:1053`，防止在校园网或公共 Wi-Fi 下被局域网内其他设备未授权访问。
- 如确需局域网共享代理，请手动修改 `allow-lan: true` 并配置 `authentication` 鉴权。

## 📜 鸣谢

* [Marzban](https://github.com/Gozargah/Marzban)
* [blackmatrix7 / ios_rule_script](https://github.com/blackmatrix7/ios_rule_script)
* [MetaCubeX / meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat)
