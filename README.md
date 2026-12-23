# 房租管家 · 房东微信小程序

房东可以按楼栋登记房间、记录水电用量、生成月账单并标记收款。小程序使用原生微信小程序、Vant Weapp 和微信云开发。

**当前开发和使用文档位于 [develop 分支](https://github.com/yxxy195940/rental-landlord/tree/develop)。** 当前页面所在的 `master` 保留早期版本，页面和账单流程有所不同。

## 开始使用

```sh
git clone --branch develop https://github.com/yxxy195940/rental-landlord.git
cd rental-landlord
npm ci
```

- [配置微信开发者工具和云环境](https://github.com/yxxy195940/rental-landlord/blob/develop/README.md)　部署五个云函数，用一间测试房完成从出租到收款的验证。
- [抄表与账单说明](https://github.com/yxxy195940/rental-landlord/blob/develop/docs/meter-and-billing.md)　核对读数、费用、开单状态和收据。
- [Java 后端项目](https://github.com/yxxy195940/rental-system/tree/master)　独立的 HTTP API。运行云开发版小程序无需启动这个服务。
