# 物流渠道判断助手

马帮 / Teambition 页面悬浮物流渠道判断助手。

当前版本：**v1.6.15**（GitHub 自动更新源）

## v1.6.15 更新

- 慢船到货时间调整为：第1周 `2027-01-31`、第2周 `2027-02-07`、第3周 `2027-02-14`
  - 主功能「慢船」勾选后的第1~3周选项、发货单「到货时间」按新日期执行
  - 「发货单生成设置 → 春节备货慢船设置」里的默认日期同步更新
  - 旧版保存的旧默认日期（2027-02-07 / 2027-02-14 / 2027-02-21，未手动改过的）自动迁移到新默认日期；手动改过的日期保留
- 凯琦不满足条件（站点 / 邮编 / 重量）时强制不给选，且不弹提示、不标红：
  - 逐票货代下拉选「凯琦」：不满足条件的行选了自动还原回原货代，无任何提示
  - 批量选凯琦（本周另一家 / 德国货代 / 欧洲其他国家货代）时：满足条件的行正常用凯琦，不满足的行静默回退到默认货代（美国 → 瑞易达、德国 → 铭运、欧洲其他国家 → 瑞易达）
  - 结果表不再出现「不可用（…）」「凯琦不可用」等负面提示
- 原「自动生成发货单 / 海运慢船判断 / 识别跑发票信息 / 发货单生成设置」及之前全部功能保持不变

## 安装 / 更新

已安装旧版本的用户不需要手动重装：

1. 打开 Tampermonkey 管理面板；
2. 找到「物流渠道判断助手」；
3. 点「检查更新」，或等待自动更新；
4. 确认版本变为 `1.6.15` 后刷新马帮 FBA 货件页。

新安装：

```text
https://raw.githubusercontent.com/kuangkuang202522/logistics-channel-assistant/main/logistics-channel-assistant.user.js
```

在已安装 Tampermonkey 的浏览器中打开上面的 raw 地址，点「安装」即可。

## 自动更新原理

脚本头部包含：

```js
// @version      1.6.15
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
