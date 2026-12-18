# 物流渠道判断助手

马帮 / Teambition 页面悬浮物流渠道判断助手。

当前版本：**v1.6.4**（GitHub 自动更新源）

## v1.6.4 更新

- **美国海运到货时间按本周统一计算**：
  - 同一自然周（周一至周日）的货件，到货日期统一为「下周三 + 20 天」
  - 例如本周 2026-12-14 至 2026-12-20 的美国海运，到货日期都是 `2027-01-12`
- 其他渠道到货时间保持不变：
  - 空运 +10 天、快递 +7 天、卡航 +25 天、铁路 +25 天
  - 非美国海运仍按 +27 天
- 保留 v1.6.3「本次只识别不生成」、v1.6.2 6 号德国站卡航包税渠道与之前全部功能

## 安装 / 更新

已安装旧版本的用户不需要手动重装：

1. 打开 Tampermonkey 管理面板；
2. 找到「物流渠道判断助手」；
3. 点「检查更新」，或等待自动更新；
4. 确认版本变为 `1.6.4` 后刷新马帮 FBA 货件页。

新安装：

```text
https://raw.githubusercontent.com/kuangkuang202522/logistics-channel-assistant/main/logistics-channel-assistant.user.js
```

在已安装 Tampermonkey 的浏览器中打开上面的 raw 地址，点「安装」即可。

## 自动更新原理

脚本头部包含：

```js
// @version      1.6.4
// @updateURL    https://raw.githubusercontent.com/kuangkuang202522/logistics-channel-assistant/main/logistics-channel-assistant.user.js
// @downloadURL  https://raw.githubusercontent.com/kuangkuang202522/logistics-channel-assistant/main/logistics-channel-assistant.user.js
```

Tampermonkey 会定期读取 `@updateURL`，发现远端 `@version` 比本地高就提示更新。

必须使用 **raw.githubusercontent.com**，不能使用 `github.com/.../blob/...` 页面地址。

## 文件说明

- `logistics-channel-assistant.user.js`：Tampermonkey 脚本（GitHub 自动更新源）
- `index.html`：GitHub Pages 安装页
- `README.md`：本文件
- `CHANGELOG.md`：版本变更记录

## 维护流程

1. 修改 `logistics-channel-assistant.user.js`；
2. 把顶部 `@version` 往上加（例如 `1.6.5`）；
3. 提交并推送脚本到 `main` 分支；
4. GitHub Pages / raw 地址会自动指向新版本；
5. 已安装用户下次「检查更新」即可升级。
