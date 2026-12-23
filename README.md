# 物流渠道判断助手

马帮 / Teambition 页面悬浮物流渠道判断助手。

当前版本：**v1.6.12**（GitHub 自动更新源）

## v1.6.12 更新

- 顶部新增页签「海运慢船判断」（橙色标签）：**海运慢船渠道判断（能发盛稳达，否则发盛稳提）**
  - 只判断当前页的「美国 + 海运」货件；非美国 / 非海运货件不参与
  - 仓库站点在盛稳达报价表内（59 个美国 FBA 仓库）→ 判断为 `盛稳达`
  - 仓库站点不在报价表内 → 判断为 `盛稳提`
  - 兼容报价表里的 `ORF2-5045`、`TOL3-43551`，按 `ORF2`、`TOL3` 识别
- 页签内展示汇总（盛稳达票数 / 盛稳提票数 / 美国海运共几票 / 其他货件不参与票数）和明细表（货件号、店铺、仓库、分区、判断结果、依据）
- 支持「判断当前页海运货件」手动重跑和「复制判断结果」
- 切换到该页签或读取页面时自动判断
- 盛稳达报价表站点清单（59 个）：ONT8、LGB8、LAX9、SBD1、SMF3、SCK4、LAS1、GYR3、GYR2、VGT2、GEU2、GEU3、MIT2、FAT2、MCE1、ABQ2、FTW1、IAH3、MDW2、MQJ1、IND9、RFD2、FWA4、DFW6、FTW5、ABE8、TEB9、MEM1、AVP1、SWF2、RMN3、RDU2、CLT2、ORF2、POC1、POC3、POC2、TCY1、TCY2、HLI2、PSP3、MCC1、SCK8、QXY8、CMH3、TEB6、TEB3、TEB4、SWF1、HGR6、LBE1、PIT2、TOL3、BNA6、MCI4、IUSJ、IUSP、IUSW、IUTE
- 原「自动生成发货单 / 识别跑发票信息 / 发货单生成设置」及之前全部功能保持不变

## 安装 / 更新

已安装旧版本的用户不需要手动重装：

1. 打开 Tampermonkey 管理面板；
2. 找到「物流渠道判断助手」；
3. 点「检查更新」，或等待自动更新；
4. 确认版本变为 `1.6.12` 后刷新马帮 FBA 货件页。

新安装：

```text
https://raw.githubusercontent.com/kuangkuang202522/logistics-channel-assistant/main/logistics-channel-assistant.user.js
```

在已安装 Tampermonkey 的浏览器中打开上面的 raw 地址，点「安装」即可。

## 自动更新原理

脚本头部包含：

```js
// @version      1.6.12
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
