# 物流渠道判断助手

马帮 / Teambition 页面悬浮物流渠道判断助手。

当前版本：**v1.6.14**（GitHub 自动更新源）

## v1.6.14 更新

- 第一页「自动生成发货单」新增「慢船」勾选 +「慢船周次（第1~3周）」选择：
  - 勾选慢船后，美国海运按 5 票一组只发 `3 个天盛 + 2 个瑞易达`
  - 天盛渠道改为 `海运盛稳达`；仓库站点不在盛稳达报价表则改 `海运盛稳提`
  - 瑞易达渠道保持不变（按原分区规则）
  - 生成的发货单「到货时间」按所选周次：第1周 `2027-02-07`、第2周 `2027-02-14`、第3周 `2027-02-21`（日期可在「发货单生成设置 → 春节备货慢船设置」里修改）
  - 结果表显示「慢船 第N周 · 预计送达 日期」标签；分组明细显示对应到货日期；自动生成时按周次分组
  - 慢船勾选状态、周次自动保存，下次打开继续生效
- 新增货代「凯琦」（凯琦物流）：
  - 渠道 `快速达`：美国海运；支持 57 个美国 FBA 仓库站点，且重量需大于 50kg（按装箱总重量，缺省取商品总重量）
  - 渠道 `T07-欧洲卡航递延-卡派`：欧洲卡航；支持 24 个站点 / 27 组站点+邮编，且重量需 21kg 以上
  - 不满足条件时结果表显示「不可用（具体原因）」，不参与发货单生成
  - 凯琦可选项加入：「本周另一家」、德国货代、新增的「欧洲其他国家货代」、美国每票货代下拉
  - 默认渠道设置新增 6 条凯琦规则（美国海运美东/美中/美西快速达、德国卡航、6 号德国站卡航、欧洲其他国家卡航 T07）
- 「发货单生成设置」里识别选项、慢船设置、凯琦默认渠道均自动保存
- 原「自动生成发货单 / 海运慢船判断 / 识别跑发票信息 / 发货单生成设置」及之前全部功能保持不变

## 安装 / 更新

已安装旧版本的用户不需要手动重装：

1. 打开 Tampermonkey 管理面板；
2. 找到「物流渠道判断助手」；
3. 点「检查更新」，或等待自动更新；
4. 确认版本变为 `1.6.14` 后刷新马帮 FBA 货件页。

新安装：

```text
https://raw.githubusercontent.com/kuangkuang202522/logistics-channel-assistant/main/logistics-channel-assistant.user.js
```

在已安装 Tampermonkey 的浏览器中打开上面的 raw 地址，点「安装」即可。

## 自动更新原理

脚本头部包含：

```js
// @version      1.6.14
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
