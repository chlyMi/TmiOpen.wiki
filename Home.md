# **Hi，您好，欢迎使用链云平台API服务**

本文档主要针对API开发者，描述链云【订单接入】接口服务的相关技术内容，如果您对文档有任何疑问，可以通过以下方式联系我们：
* 加入开发者QQ群：480443666

## **订单API文档**

### **1 调用方式**

#### 1.1 请求说明

##### 1.1.1 服务地址
链云系统订单服务使用的域名访问地址为：t2.tf56.com。

##### 1.1.2 通信协议
链云系统订单服务的所有接口均通过*https*进行通信，提供高安全性的通信通道

##### 1.1.3 请求方法
所有接口都只支持POST请求。

##### 1.1.4 字符编码
所有接口均使用UTF-8编码。

#### 1.2 公共参数   ---//TODO

#### 1.3 接口鉴权  ---//TODO

### **2 服务介绍**

#### 2.1 创建订单

#### 2.1.1 接口描述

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
