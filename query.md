
接口名称：/tmsMiWeb/OrderView/createOrder

功能说明：用于创建链云系统订单。

#### 2.1.2 输入参数

|       参数(一级)  |  参数(二级)   |  类型     | 必须 |    说明  |
|---------------|----------|------|----------|--------|
| orderNo||String|是| 订单号 |
| waybillNo||String|是| 运单号 |
| tmiBizWaybillNum||String|是| 运单编码 |
| receiverId||String|是| 收货人会员ID |
| receiverName||String|是| 收货人姓名 |
| receiverAddress||String|是| 收货人地址 |
| receiverFullAddress||String|是| 收货详细地址 |
| receiverMobile||String|是| 收货人手机号 |
| receiverPhone||String|是| 收货人联系方式 |
| senderName||String|是| 发货人姓名 |
| senderAddress||String|是| 发货人地址 |
| senderFullAddress||String|是| 发货详细地址 |
| senderMobile||String|是| 发货人手机号 |
| senderPhone||String|是| 发货人联系方式 |
| tmiGoodsNum||String|是| 货物编码 |
| goodsName||String|是| 货物名称 |
| goodsNumber||String|是| 货物数量(件) |
| goodsWeight||String|是| 货物重量(kg) |
| goodsVolume||String|是| 体积(m3) |
| goodsValue||String|是| 货物价值 |
| orderStatus||String|是| 订单状态 |
| payMethod||String|是| 付款方式 |
| wayFee||String|是| 运费 |
| sendPayFee||String|是| 现付金额 |
| receivePayFee||String|是| 到付金额 |
| returnPayFee||String|是| 回单付金额 |
| monthClearing||String|是| 月结金额 |
| agentExtractFee||String|是| 代收货款手续费 |
| insuranceFee||String|是| 保险费 |
| deliveryPayFee||String|是| 送货费 |
| takePayFee||String|是| 接货费 |
| receiptMethod||String|是| 回单类型 |
| customerOrderNo||String|是| 客户单号 |
| pickMethod||String|是| 接货方式 |
| deliveryMethod||String|是| 配送方式 |
| agentFee||String|是| 货款金额 |
| agentType||String|是| 代收货款类型 |
| payeeMobile||String|是| 收款人手机号 |
| payeeName||String|是| 收款人姓名 |
| payeeAccount||String|是| 收款人账号 |
| payeeIDCard||String|是| 收款人身份证 |
| controlGoods||String|是| 是否控货 |
| orderSource||String|是| 订单来源 |
| remark||String|是| 备注 |
| codType||String|是| 产品类型 |
|goodsList||List|是|货物列表|
||goodsName|String|是|货物名称|
||goodsType|String|是|货物名称|
||goodsWeight|BigDecimal|是|货物名称|
||goodsVolume|BigDecimal|是|货物名称|



#### 2.1.3 输出参数


#### 2.1.4 响应状态码

#### 2.1.5 示例