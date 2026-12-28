# 物流渠道判断助手

马帮 / Teambition 页面悬浮物流渠道判断助手。

当前版本：**v1.6.16**（GitHub 自动更新源）

## v1.6.16 更新

- 修复商品备注自动识别的春节备货慢船货件无法逐票改货代的问题：
  - 春节备货货件默认仍走天盛 + 海运盛稳达（站点不支持则海运盛稳提）
  - 逐票货代下拉可以正常改成瑞易达 / 铭运等其他货代；改成瑞易达时渠道按瑞易达原分区规则（如美东-美森限时达、美西/美中-美森正班卡派），不再强制锁死天盛
  - 手动勾选「慢船」模式同样支持逐票切换货代（天盛走海运盛稳达/盛稳提，瑞易达渠道不变）
  - 改货代后「春节备货/慢船 第N周 · 预计送达 日期」标签和到货日期保持不变
- 原「自动生成发货单 / 海运慢船判断 / 识别跑发票信息 / 发货单生成设置」及之前全部功能保持不变

## 安装 / 更新

已安装旧版本的用户不需要手动重装：

1. 打开 Tampermonkey 管理面板；
2. 找到「物流渠道判断助手」；
3. 点「检查更新」，或等待自动更新；
4. 确认版本变为 `1.6.16` 后刷新马帮 FBA 货件页。

新安装：

```text
https://raw.githubusercontent.com/kuangkuang202522/logistics-channel-assistant/main/logistics-channel-assistant.user.js
```

在已安装 Tampermonkey 的浏览器中打开上面的 raw 地址，点「安装」即可。

## 自动更新原理

脚本头部包含：

```js
// @version      1.6.16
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
2. 把顶部 `@version` 往上加（例如 `1.6.9`）；
3. 提交并推送脚本到 `main` 分支（同时更新 `index.html`、`README.md`、`CHANGELOG.md`）；
4. GitHub Pages / raw 地址会自动指向新版本；
5. 已安装用户下次「检查更新」即可升级。
