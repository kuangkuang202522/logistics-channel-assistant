# 物流渠道判断助手

马帮 / Teambition 页面悬浮物流渠道判断助手。

当前版本：**v1.6.9**（GitHub 自动更新源）

## v1.6.9 更新

- 简化「自动生成发货单」页签：
  - 下方分组明细表默认收起，避免与上方渠道判断结果重复、面板不再一大长串
  - 保留一行生成栏：`确认并自动生成全部（N 组）`、`查看分组明细` 和分组摘要（按货代显示组数）
  - 点「查看分组明细」仍可展开原分组表，按组修改物流渠道、单组生成
  - 每次重新识别后，分组明细自动恢复为收起状态
- 保留 v1.6.8 三个页签、默认渠道设置及之前全部功能

## 安装 / 更新

已安装旧版本的用户不需要手动重装：

1. 打开 Tampermonkey 管理面板；
2. 找到「物流渠道判断助手」；
3. 点「检查更新」，或等待自动更新；
4. 确认版本变为 `1.6.9` 后刷新马帮 FBA 货件页。

新安装：

```text
https://raw.githubusercontent.com/kuangkuang202522/logistics-channel-assistant/main/logistics-channel-assistant.user.js
```

在已安装 Tampermonkey 的浏览器中打开上面的 raw 地址，点「安装」即可。

## 自动更新原理

脚本头部包含：

```js
// @version      1.6.9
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
