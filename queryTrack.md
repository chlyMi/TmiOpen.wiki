接口名称：/tmsMiOpen/OrderView/queryTrack

请求方法：GET

接口说明:查询该承运商下的运单的物流信息。每日超过查询的请求次数后，需校验图片验证码。

 

#### 输入参数    

| 参数名称     | 类型     | 是否必须     | 说明|       
|--------|-------|--------|-----------|  
| orderNum| String | 是|运单号 |


#### 输出参数
| 参数名称     | 类型     | 默认值     | 描述   |    
|-------------|-------|------|-----------|
|tmiBizOrderNum | String |  | 订单编码|
| tmiBizWaybillNum | String |  | 运单编码|
| waybillStatus | String |  | 状态|
| status | String |  | 状态(异常等)|
| acceptTime | String |  | 接收时间|
| acceptStation | String |  | 接收地点|
| operatorDetails | String |  | 操作人|
| contactTel | String |  |  联系方式|
| currentWarehouseId | String |  | 当前网点|
| nextWarehouseId | String |  | 下一站网点|
| remark | String |  | 备注|
| inputManId | String |  | 创建人ID|
| inputMan | String |  | 创建人|
| inputDate | String |  | 创建日期|
| currentWarehouseName | String |  | 当前网点名称|
| currentCity | String |  |  当前城市|
| nextWarehouseName | String |  | 下一站网点名称|
| nextCity | String |  | 下一站城市|

#### 请求示例

##### 请求参数
   
<p>http://t2.tf56.com/tmsMiOpen/OrderView/queryTrack?orderNum=9E57M7OD18022600000019&appKey=1f43bc89f2e923d6&sign=695856f3938ffceb0df010e7248ab370&timeStamp=1519545371689
</p>
    
##### 响应数据
<pre><code>
[
    {
        "tmiBizTrackId": 1619857,
        "tmiBizOrderNum": "9E57M7OD18022600000019",
        "tmiBizWaybillNum": "9E57M7WB1802260000004F",
        "waybillStatus": "开单",
        "status": null,
        "acceptTime": null,
        "acceptStation": "由【石家庄网点】的【操作员1】创建了运单，运单号：1802260000001",
        "operatorDetails": null,
        "contactTel": null,
        "currentWarehouseId": 814,
        "nextWarehouseId": null,
        "remark": null,
        "inputManId": 995304763,
        "inputMan": "石家庄操作员",
        "inputDate": 1519614782000,
        "currentWarehouseName": null,
        "currentCity": null,
        "nextWarehouseName": null,
        "nextCity": null,
        "attachmentList": null,
        "waybillNo": null
    },
    {
        "tmiBizTrackId": 1619855,
        "tmiBizOrderNum": "9E57M7OD18022600000019",
        "tmiBizWaybillNum": "9E57M7WB18022600000018",
        "waybillStatus": "在途",
        "status": null,
        "acceptTime": null,
        "acceptStation": "运单在【石家庄网点】，由【操作员2】装车，运单号：[1802260000001]",
        "operatorDetails": null,
        "contactTel": null,
        "currentWarehouseId": 814,
        "nextWarehouseId": null,
        "remark": null,
        "inputManId": 995304763,
        "inputMan": "石家庄操作员",
        "inputDate": 1519614782000,
        "currentWarehouseName": null,
        "currentCity": null,
        "nextWarehouseName": null,
        "nextCity": null,
        "attachmentList": null,
        "waybillNo": null
    }
]
</code></pre>
