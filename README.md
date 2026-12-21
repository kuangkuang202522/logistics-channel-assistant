# 物流渠道判断助手

马帮 / Teambition 页面悬浮物流渠道判断助手。

当前版本：**v1.6.8**（GitHub 自动更新源）

## v1.6.8 更新

- **v1.6.8 面板顶部改为三个切换页签**：
  - 【自动生成发货单】：渠道判断结果、自动生成发货单列表和读取 / 复制按钮
  - 【识别跑发票信息】：整页货件信息检查（Reference ID / 发货单号 / 已发货状态）
  - 【发货单生成设置】：识别与分组设置 + 默认渠道设置
- **新增「默认渠道设置」（32 条规则，修改后自动保存，下次打开继续生效）**：
  - 支持美国海运各分区、美国空运普货 / 药贴、加拿大海运 / 卡航 / 空运、德国空运 / 卡航、6 号德国站包税卡航、英国空运 / 卡航、欧洲其他国家卡航、快递
  - 可按货代分别设置生成发货单时默认选择的渠道；下拉可选马帮渠道名，也可手动输入临时渠道名
  - 识别与分组设置（运输方式、5 票分组、天盛票数、本周另一家、空运货型 / 货代、德国 / 英国 / 加拿大货代）同样自动保存
  - 提供「恢复默认渠道」按钮
- **v1.6.7 整页货件信息检查优化**：
  - `IN_TRANSIT 已发货` 与 `SHIPPED 已发货` 都算正常
  - 汇总右侧附异常货件号和创建人
  - 默认识别后只显示异常行（无异常则留空），可点「显示全部」切换
- **v1.6.6 新增「整页货件信息检查」**：
  - 提取当前页全部货件，逐票检查 Reference ID 不能为空、发货单号（SP…）不能为空、最右侧状态显示已发货
  - 异常行标红，支持复制检查结果
- 保留 v1.6.5 及之前全部规则（英国 / 德国空运优先瑞易达、天盛海运特例仓盛森提、6 号德国站包税卡航、美国海运到货时间按周统一、本次只识别不生成等）

## 安装 / 更新

已安装旧版本的用户不需要手动重装：

1. 打开 Tampermonkey 管理面板；
2. 找到「物流渠道判断助手」；
3. 点「检查更新」，或等待自动更新；
4. 确认版本变为 `1.6.8` 后刷新马帮 FBA 货件页。

新安装：

```text
https://raw.githubusercontent.com/kuangkuang202522/logistics-channel-assistant/main/logistics-channel-assistant.user.js
```

在已安装 Tampermonkey 的浏览器中打开上面的 raw 地址，点「安装」即可。

## 自动更新原理

脚本头部包含：

```js
// @version      1.6.8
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
