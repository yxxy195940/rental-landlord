# 抄表、开单与收款

[返回运行指南](../README.md) · [抄表云函数](../cloudfunctions/meter/index.js) · [账单云函数](../cloudfunctions/bill/index.js)

## 用什么字段对账

从一个房间的 `_id` 开始，沿 `roomId` 查抄表和账单，再用账单的 `_id` 查收据。核对时同时确认房东身份、楼栋和业务月份，避免把不同楼栋的同名房间混在一起。

| 集合 | 主要字段 | 用途 |
| --- | --- | --- |
| `buildings` | `_id`、`name`、`landlordId` | 确定楼栋和房东 |
| `rooms` | `buildingId`、`roomName`、`status`、`monthlyRent`、`waterPrice`、`electricityPrice` | 确定出租状态和计价标准 |
| `meter` | `roomId`、`readingMonth`、`meterType`、`recordDate`、`isBilled` | 水电分开记录，区分当期读数与已结算基数 |
| `bills` | `roomId`、`billMonth`、`waterMeterReadingId`、`electricityMeterReadingId`、`snapshot`、`totalAmount`、`status` | 追溯开单时采用的读数和费用 |
| `receipts` | `billId`、`receiptNo`、`amount`、`receiptDate` | 核对单笔收款 |

`readingMonth` 和 `billMonth` 使用 `YYYY-MM`。`recordDate` 是实际抄表时间，补录时可能与业务月份不同。`landlordId` 用于区分房东，排查问题时请用自建测试数据，避免把租客电话、云数据库导出文件和完整日志附到公开问题中。

## 为什么上次读数和预期不同

批量页面通过 `getRoomsForBatchMeter` 取数据，`batchRecord` 逐条调用 `submitMeterReading`。水表和电表各自选择基数。

1. 按房东、房间、表类型查 `isBilled = true` 的记录，按 `recordDate`、`createdAt` 倒序取最近一条。初始化记录也可作为基数。
2. 查不到时，分别回退到房间的 `lastWaterReading`、`lastElectricityReading`，缺省为 0。
3. 本次用量取本次读数减基数，负值按 0 计。换表、倒转或补录旧月份前需人工核实。
4. 最近一条同类型读数尚未开单时，再次保存可能覆盖该条。该查询没有限定月份，跨月前应先核对并处理上期未开单记录。

## 一张账单经过哪些状态

| 状态 | 页面行为 | 应核对的记录 |
| --- | --- | --- |
| 0 未开单 | 点列表项进入 `preview` | 列表可以动态生成这一项，此时可能还没有账单 ID |
| 1 待支付 | 确认开单触发 `create` | `bills` 中出现正式账单，关联的抄表记录应标为已开单 |
| 2 已支付 | 确认已到账后触发 `markPaid` | 核对 `paidAmount`、`paidAt` 和 `receipts.billId` |
| 3 已作废 | 普通列表排除该状态 | 查历史数据时保留原账单编号 |

预览按房间和账单月份分别读取水、电记录。水费和电费各自按用量乘单价、四舍五入到分，再加上月租、卫生费、管理费、网费和其他费用。缺少某种表的记录时，该项可能显示 0 元。确认开单前应核实两种表是否都已保存。

## 常见问题

| 现象 | 先查什么 |
| --- | --- |
| 构建后找不到 Vant | 在仓库根目录执行 `npm ci`，再用微信开发者工具构建 npm，核对 `miniprogram_npm` 和报错页面的组件路径 |
| 楼栋为空或云函数找不到 | 核对当前 AppID、云环境、函数部署位置和当前微信身份。切换测试账号后可见的房间也会变化 |
| 批量保存成功但少了读数 | 即使请求返回 `code = 200`，也要核对 `successCount`、`errorCount` 和 `errors`，只补录失败项 |
| 已开单又出现未开单项 | 先按房间和月份查 `bills`，再对照两种表的 ID 和 `isBilled`。不要直接重复开单 |
| 显示已支付但找不到收据 | 单笔收款先更新账单，再尝试写入收据。按 `billId` 查收据并看 `bill` 云函数日志，避免重复登记收款 |
| 首页与列表数字不一致 | 核对当前月份、楼栋筛选和作废状态，再比较 `getStatistics` 与 `list`。待处理数量可能包含预览项，预览项尚无正式应收金额 |
