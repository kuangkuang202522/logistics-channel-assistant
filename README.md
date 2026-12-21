# 物流渠道判断助手

马帮 / Teambition 页面悬浮物流渠道判断助手。

当前版本：**v1.6.11**（GitHub 自动更新源）

## v1.6.11 更新

- 铭运卡航渠道统一选择 `欧洲卡航-卡派递延（不包税）`：
  - 德国卡航（非 6 号德国站）→ `欧洲卡航-卡派递延（不包税）`
  - 6 号德国站卡航 → `欧洲卡航-卡派递延（不包税）`
  - 英国卡航 → `欧洲卡航-卡派递延（不包税）`
  - 欧洲其他国家卡航（法 / 意 / 西 / 荷 / 波）→ `欧洲卡航-卡派递延（不包税）`
- 铭运可选渠道列表新增 `欧洲卡航-卡派递延（不包税）`，生成发货单时可按该名称匹配
- 「发货单生成设置」同步更新铭运卡航默认值，并补充「欧洲其他国家卡航」的铭运规则（共 33 条）
- 兼容旧版已保存设置：保存值仍是旧默认（说明没改过）的铭运卡航项自动跟随新默认；用户手工改过的值保持不变
- 瑞易达卡航、其他国家及之前全部功能保持不变

## 安装 / 更新

已安装旧版本的用户不需要手动重装：

1. 打开 Tampermonkey 管理面板；
2. 找到「物流渠道判断助手」；
3. 点「检查更新」，或等待自动更新；
4. 确认版本变为 `1.6.11` 后刷新马帮 FBA 货件页。

新安装：

```text
https://raw.githubusercontent.com/kuangkuang202522/logistics-channel-assistant/main/logistics-channel-assistant.user.js
```

在已安装 Tampermonkey 的浏览器中打开上面的 raw 地址，点「安装」即可。

## 自动更新原理

脚本头部包含：

```js
// @version      1.6.11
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
