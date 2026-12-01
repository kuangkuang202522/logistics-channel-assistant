# 物流渠道判断助手

马帮 / Teambition 页面悬浮物流渠道判断助手。

当前版本：**v1.6.0**（GitHub 自动更新源）

## v1.6.0 更新

- **瑞易达英国卡航**改为选择 `英国卡航VAT`
- **铭运英国卡航**保持 `英国卡航-递延（不包税）`
- 生成发货单时自动填写「到货时间」，以生成当天为起点：
  - 海运：+27 天
  - 空运：+10 天
  - 快递：+7 天
  - 卡航：+25 天
  - 铁路：+25 天（按卡航口径）
- 保留 v1.5.3 的全部规则，不降级

## 安装 / 更新

已安装 v1.5.x 的用户不需要手动重装：

1. 打开 Tampermonkey 管理面板；
2. 找到「物流渠道判断助手」；
3. 点「检查更新」，或等待自动更新；
4. 确认版本变为 `1.6.0` 后刷新马帮 FBA 货件页。

新安装：

```text
https://raw.githubusercontent.com/kuangkuang202522/logistics-channel-assistant/main/logistics-channel-assistant.user.js
```

在已安装 Tampermonkey 的浏览器中打开上面的 raw 地址，点「安装」即可。

## 自动更新原理

脚本头部包含：

```js
// @version      1.6.0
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
2. 把顶部 `@version` 往上加（例如 `1.6.1`）；
3. 提交并推送脚本到 `main` 分支；
4. GitHub Pages / raw 地址会自动指向新版本；
5. 已安装用户下次「检查更新」即可升级。
