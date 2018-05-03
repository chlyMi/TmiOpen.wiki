接口名称：/tmsMiOpen/OrderView/queryOrderGPS

请求方法：GET

接口说明:查询运单的GPS信息

 

### 输入参数    

| 参数名称     | 类型     | 是否必须     | 说明|       
|--------|-------|--------|-----------|  
| orderNum| String | 是|运单号 |


### 输出参数
|       参数 |   |  类型     | 必填 |    说明  |
|---------------|----------|------|----------|--------| 
| sendLongitude |BigDecimal |  | 发货地经度|
| sendLatitude | BigDecimal |  | 发货地纬度|
| receiverLongitude | BigDecimal |  | 收货地经度|
| receiverLatitude | BigDecimal |   | 收货地纬度|
| currentLongitude | BigDecimal |  | 当前所在地经度|
| currentLatitude | BigDecimal |  | 当前所在地纬度|




### 请求示例

#### 请求数据
<pre><code>
http://t2open.tf56.com/tmsMiOpen/OrderView/queryOrderGPS?appKey=458f2fe93ed5fd49&sign=4D769F323F54AE0CD920BDC01F6563E051A9A22D&timeStamp=1519870294972&orderNum=LTA5E9OD17082400000011
</code></pre>


#### 返回数据

##### 成功

<pre><code>
{
"namespace": "TmiOpen",
"code": 0,
"message": "操作成功",
"data": 
	{
	  "sendLongitude": 117.2431210000000,
	  "sendLatitude": "39.1132150000000",
          "receiverLongitude": 114.2784828756737,
	  "receiverLatitude": 22.6069813375885,
	  "receiverLongitude": 114.2784828756737,
	  "currentLatitude":22.6069813375885 
	}
}
</code></pre>



##### 失败

<pre><code>
{
  "message": "字段【平台订单编码】不能为空",
  "code": 400
}
</code></pre>

