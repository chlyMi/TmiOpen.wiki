
接口名称：/tmsMiWeb/OrderView/createOrder

功能说明：用于创建链云系统订单。

#### 2.1.2 输入参数

|       参数(一级)  |  参数(二级)   |  类型     | 必须 |    说明  |
|---------------|----------|------|----------|--------|
| orderNo||String|是| 订单号 |
| customerOrderNo||String|否| 客户单号 |
| senderName||String|是| 发货人姓名 |
| senderPhone||String|是| 发货人联系电话 |
| senderAddress||String|是| 发货人地址(省市区) |
| senderFullAddress||String|是| 发货详细地址 |
| receiverName||String|是| 收货人姓名 |
| receiverPhone||String|否| 收货人联系电话 |
| receiverAddress||String|是| 收货人地址(省市区)|
| receiverFullAddress||String|否| 收货详细地址 |
| pickMethod||String|是| 上门提货[是,否] |
| deliveryMethod||String|是| 配送方式[自提,配送,直送] |
| controlGoods||String|是| 是否控货[是,否] |
| receiptMethod||String|是| 回单要求[无需回单,原单返回,打收条,签信封,签回单盖章,传真返回] |
| receiptNum||Integer|否| 回单数量 |
| wayFee||BigDecimal|是| 运费 |
| goodsValue||BigDecimal|否| 运费 |
| goodsCustomValue||BigDecimal|否| 保价费 |
| packingFee||BigDecimal|否| 包装费 |
| deliveryPayFee||BigDecimal|否| 送货费 |
| upstairsFee||BigDecimal|否| 上楼费 |
| takePayFee||BigDecimal|否| 接货费 |
| otherFee||BigDecimal|否| 其他费 |
| agentFee||BigDecimal|否| 货款金额 |
| agentType||String|否| 代收货款类型 |
| codType||String|否| 产品类型[保付,秒付] |
| payeeMobile||String|否| 收款人手机号 |
| payeeName||String|否| 收款人姓名 |
| payeeAccount||String|否| 收款人账号 |
| payeeIDCard||String|否| 收款人身份证 |
| agentExtractFee||BigDecimal|否| 货款手续费 |
| payMethod||String|是| 付款方式[现付,到付,回单付,月结,混合支付,免费] |
| sendPayFee||BigDecimal|否| 现付 |
| receivePayFee||BigDecimal|否| 到付 |
| returnPayFee||BigDecimal|否| 回单付 |
| monthClearing||BigDecimal|否| 月结 |
| remark||String|否| 备注 |
|**goodsList**||**List**|**是**|**货物列表**|
||goodsName|String|是|货物名称|
||goodsNumber|Integer|是| 货物数量(件) |
||goodsWeight|BigDecimal|否| 货物重量(kg),重量体积二选一必填 |
||goodsVolume|BigDecimal|否| 体积(m3) ,重量体积二选一必填|
||goodsType|String|否|类型|
||goodsPackage|String|否|包装|
||goodsPrice|BigDecimal|否|单价(元)|
||goodsUnit|String|否| 单位 |



#### 2.1.3 输出参数([公共参数](commParams)(已忽略))

|       参数    |  类型     | 默认值 |    说明  |
|---------------|----------|----------|--------|
| namespace|String|TmsMi| 命名空间 |
| code|int|0| 状态码(0正常,非0异常) |
| message|String|| 提示信息 |
| data|String|| 返回信息 |
| result|String|success| 状态 |
| msg|String||  |






#### 2.1.4 响应状态码

#### 2.1.5 示例