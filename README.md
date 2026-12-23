# 房租管家 · 房东微信小程序

个人房东可以按楼栋管理房间、登记出租、批量抄表、核对月账单和记录收款。小程序使用微信云开发，开单和收款由房东确认。标记收款只记录到账结果，不会从租客账户扣款。

[从零配置](#本地运行) · [用一间房验收](#用一间房验收) · [数据模型与排错](docs/meter-and-billing.md) · [Java 后端](https://github.com/yxxy195940/rental-system/tree/master)

## 本地运行

以下步骤适用于 `develop` 分支。准备微信开发者工具、开通云开发的小程序 AppID、独立的测试云环境以及 Node.js 和 npm。

```sh
git clone --branch develop https://github.com/yxxy195940/rental-landlord.git
cd rental-landlord
npm ci
```

1. 在微信开发者工具中导入含 [project.config.json](project.config.json) 的仓库根目录，选择自己的 AppID。点击「工具 → 构建 npm」，确认能解析 `@vant/weapp` 组件。
2. 在 [utils/config.js](utils/config.js) 中保留 `useCloud: true`，将 `cloudConfig.env` 设成测试环境 ID。同步检查 [app.js](app.js) 中 `wx.cloud.init` 的备用环境，避免写入其他环境。
3. 在同一环境创建 `buildings`、`rooms`、`meter`、`bills`、`receipts` 五个集合。业务读写走云函数，避免给客户端开放全库读写。
4. 关联 [cloudfunctions](cloudfunctions) 和测试环境，对 `user`、`building`、`room`、`meter`、`bill` 分别执行「上传并部署：云端安装依赖」。修改云函数后需重新部署对应目录。
5. 编译后打开「房间」，新建测试楼栋并重新进入，确认能读回数据。查询提示缺少索引时，按云函数日志中的字段和排序方向在对应环境建索引。

小程序可独立运行，无需导入 SQL 或启动 Java 服务。若要接入 HTTP 接口，先核对鉴权、路径和字段映射，单独切换 `useCloud` 不能完成对接。

## 用一间房验收

准备一个空的测试楼栋，所有操作选同一个月份。下面的金额使用虚构数据，方便逐项核对。

| 步骤 | 操作 | 预期结果 |
| --- | --- | --- |
| 1 | 在「房间」添加 101，设月租 1,000 元、水价 4 元、电价 1 元，其余费用填 0 | 房间出现在所选楼栋下 |
| 2 | 登记出租，设初始水表为 10、电表为 100 | 房间已出租，两个读数可用于计算首期用量 |
| 3 | 「首页 → 批量抄表」，分别录入水表 13、电表 120 并保存 | 用水 3，用电 20 |
| 4 | 「查看账单」或「首页 → 账单中心」，点 101 的未开单项 | 水费 12 元、电费 20 元，**合计 1,032 元** |
| 5 | 核对后点「确认开单」，返回列表再次进入详情 | 账单已开，状态为未收款 |
| 6 | 在测试环境点「标记收款」，刷新账单并核对首页对应月份 | 账单已收款，核对实收金额和收据记录 |

## 从页面找到实现

| 工作 | 页面 | 对应云函数 |
| --- | --- | --- |
| 楼栋、房间和租客 | [房间列表](pages/rooms/rooms.js) · [出租登记](pages/rent-register/rent-register.js) · [退租](pages/checkout-register/checkout-register.js) | [building](cloudfunctions/building/index.js) · [room](cloudfunctions/room/index.js) |
| 初始读数与月度用量 | [初始抄表](pages/meter-init/meter-init.js) · [批量抄表](pages/meter-batch/meter-batch.js) · [历史](pages/meter-history/meter-history.js) | [meter](cloudfunctions/meter/index.js) |
| 开单与核账 | [账单中心](pages/bills/bills.js) · [预览](pages/bill-create/bill-create.js) · [详情](pages/billDetail/billDetail.js) | [bill](cloudfunctions/bill/index.js) |
| 身份与请求 | [应用入口](app.js) · [请求封装](utils/request.js) | [user](cloudfunctions/user/index.js) |

页面导航见 [app.json](app.json)。排查读数被覆盖、账单金额不符或收据缺失时，参阅[抄表与账单说明](docs/meter-and-billing.md)。
