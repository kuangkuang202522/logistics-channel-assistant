# 物流渠道判断助手

马帮 / Teambition 页面悬浮物流渠道判断助手。

当前版本：**v1.6.10**（GitHub 自动更新源）

## v1.6.10 更新

- 「识别与分组设置」移回「自动生成发货单」页签顶部：
  - 运输方式、美国按 5 个货件一组、天盛票数/组、本周另一家、美国空运货型 / 货代、德国 / 英国 / 加拿大货代回到主功能页签
  - 修改后仍自动保存
- 页签做区分标识：
  - 第一个「自动生成发货单」带 `主功能` 标签、主色高亮，明确是主要功能
  - 第二个「识别跑发票信息」选中为独立青色
  - 第三个「⚙ 发货单生成设置」移到页签栏右侧，齿轮图标 + 虚线边框，选中为深灰色，明确是自定义设置类
- 「发货单生成设置」页签只保留「⚙ 自定义设置 · 默认渠道（生成时默认选择的渠道）」
- 保留 v1.6.9 生成栏默认收起及之前全部功能

## 安装 / 更新

已安装旧版本的用户不需要手动重装：

1. 打开 Tampermonkey 管理面板；
2. 找到「物流渠道判断助手」；
3. 点「检查更新」，或等待自动更新；
4. 确认版本变为 `1.6.10` 后刷新马帮 FBA 货件页。

新安装：

```text
https://raw.githubusercontent.com/kuangkuang202522/logistics-channel-assistant/main/logistics-channel-assistant.user.js
```

在已安装 Tampermonkey 的浏览器中打开上面的 raw 地址，点「安装」即可。

## 自动更新原理

脚本头部包含：

```js
// @version      1.6.10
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
