## 接口描述  
> 运单物流跟踪  
> _查询该承运商下的运单的物流信息。每日超过查询的请求次数后，需校验图片验证码。_

## 基本信息
> 请求类型: HTTP  
> 接口地址: https://t2.tf56.com/tmsMiWeb/PublicAccOrderView/qryWaybillTracks  
> 请求方式: POST  
> 数据类型: Content-Type:application/json; charset=UTF-8  
> 响应类型: JSON  
> 接口状态: 启用  

## 请求参数    

> 参数名称     | 类型     | 是否必须    | 默认值     | 描述       
> :-------- | :-------:| :--------:| :------: | :-----------:    
> waybillNo| String | true| | 运单号 
> partyId| String | true| | 承运商ID  
> securityCode | String | false | | 验证码(加密) 
> securityCodeQry| String | false | | 请求验证码 

## 响应数据
> 参数名称     | 类型     | 是否必须     | 描述       
> :-------- | :-------:| :------: | :-----------: 
> retCode| String | false| 返回码 0：无数据 -1：需校验验证码
> retMsg| String | false| 错误信息
> securityCode | String | false| 验证码(加密)
> base64Image| String | false | 验证码图片（base64)
> partyId | String | false | 承运商ID
> tmiCarrierName | String | false | 承运商名称
> tmiCarrierMobile | String | false | 承运商手机号
> startShortAddress | String | false | 始发地址
> endShortAddress | String | false | 到达地址 
> TmiBizTracks | Array[] | false | 运单物流信息
> -tmiBizTrackId | Long | false | 物流信息自增id
> -tmiBizOrderNum | String | false | 订单编码
> -tmiBizWaybillNum | String | false | 运单编码
> -waybillStatus | String | false | 状态
> -status | String | false | 状态(异常等)
> -acceptTime | String | false | 接收时间
> -acceptStation | String | false | 接收地点
> -operatorDetails | String | false | 操作人
> -contactTel | String | false |  联系方式
> -currentWarehouseId | String | false | 当前网点
> -nextWarehouseId | String | false | 下一站网点
> -remark | String | false | 备注
> -inputManId | String | false | 创建人ID
> -inputMan | String | false | 创建人
> -inputDate | String | false | 创建日期
> -currentWarehouseName | String | false | 当前网点名称
> -currentCity | String | false |  当前城市
> -nextWarehouseName | String | false | 下一站网点名称
> -nextCity | String | false | 下一站城市

## 响应数据示例
> `{
>     "namespace":"TmsMi",
>     "code":0,
>     "message":"操作成功",
>     "data":{
>         "retCode":"",
>         "retMsg":"",
>         "securityCode":"M+O5/mbyPq89uV9VwET8dw==",
>         "base64Image":"/9j/4AAQSkZJRgABAgAAAQABAAD/2wBDAAgGBgcGBQgHBwcJCQgKDBQNDAsLDBkSEw8UHRofHh0a HBwgJC4nICIsIxwcKDcpLDAxNDQ0Hyc5PTgyPC4zNDL/2wBDAQkJCQwLDBgNDRgyIRwhMjIyMjIy MjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjL/wAARCAAgAEoDASIA AhEBAxEB/8QAHwAAAQUBAQEBAQEAAAAAAAAAAAECAwQFBgcICQoL/8QAtRAAAgEDAwIEAwUFBAQA AAF9AQIDAAQRBRIhMUEGE1FhByJxFDKBkaEII0KxwRVS0fAkM2JyggkKFhcYGRolJicoKSo0NTY3 ODk6Q0RFRkdISUpTVFVWV1hZWmNkZWZnaGlqc3R1dnd4eXqDhIWGh4iJipKTlJWWl5iZmqKjpKWm p6ipqrKztLW2t7i5usLDxMXGx8jJytLT1NXW19jZ2uHi4+Tl5ufo6erx8vP09fb3+Pn6/8QAHwEA AwEBAQEBAQEBAQAAAAAAAAECAwQFBgcICQoL/8QAtREAAgECBAQDBAcFBAQAAQJ3AAECAxEEBSEx BhJBUQdhcRMiMoEIFEKRobHBCSMzUvAVYnLRChYkNOEl8RcYGRomJygpKjU2Nzg5OkNERUZHSElK U1RVVldYWVpjZGVmZ2hpanN0dXZ3eHl6goOEhYaHiImKkpOUlZaXmJmaoqOkpaanqKmqsrO0tba3 uLm6wsPExcbHyMnK0tPU1dbX2Nna4uPk5ebn6Onq8vP09fb3+Pn6/9oADAMBAAIRAxEAPwD2WOTT be2tFnto98iINxhGOQMksRjvzVlbK2hUMttHPCwyCI1LKP8A2YY+p+ueGwtG+mWU+N0cahZPlzld u0jHcZwT9KiiaCO5U2ayW8cpIL7Mq7Z+Xr2+9wMVlOtTptKTs2JyS3LT2VudssNvbSIRnZ5a/MPV T/jweOnWlt4LC5i8yO1h64ZTEAVPcEdjUF9fR6Fp1zqF1EDGhUt9nHLktjO0nAOSOc8/pWda61b6 nqkTabFdsJkV3nWP90j7c+XI3IztwO+047k1tZ7hdXsbv2Cz/wCfSD/v2KozWOmhZXRI2CHMyIw4 GefcY5OBjOMVFrnimy0KzN1NDdTxLIY3+zxg+WRjlskYGSBn1Iqr4l8V6NocVjLfW73cd2rNA8CJ IMDac5JHB3DpWkKFSpblV77fIiVWEb8z2NX7Nax/O1tbPbtyJAi/KD68dPf8+5pwsLWdGD2lsI2w UaM8sPXIAx26Gs2TUrOHVotCgiuIrm6t3KHbuSEAHllJxjI4IyGOeawpprixmtH0vWJLyZpG3QPP 5inH3iR0C9TkkcHPGCahxatfqbQSndJnYvpdm80cnkRrsz8qoArZ9RjmuTvVCX1wqgBRKwAA4AzX btkKdoBbHAJwM1xF6Sb64JUqTK3B6jmpJOlch/D6gMPlhTdjnHAPOPaqhFu9qsbXFwZlwPJbONw7 Djj0HpmrMFxZiztT9rjjnESrnf3A6MM8jr19eMGizvYIJHhkuI9rNuQiUMqjH3QeOOOPy9CeHEYJ VqnPdbW1V/1REoXdzL8bK0nhTUJW8towIjCyE5wXXOexHSrHhy5SHSdKtx5ccZtV+6uAXYKRkdif mP8Atde/Fq5vbaGeEQTI2QQNjriPA9yBg8Db3xkYI5UXNjeGO4W5jt5Vf5iCAW4I79evBI6enNd9 9LFW1uVfE2nNqem3lrP5PlTQvHDksNr7d4ZiOwaMcD/6x8ysVk8UeG7yS4uAE0fSBEPNUfLIJS6l B0GY4whbg/WvWHv0MkZaa3kET5zHIFLHaR0Y4x83XJ6flNLqNnNbHEsciOCrIZAjEdOhx/SuzDYx 0IOKV9U15d/vRhWw6qSu30t/XocF4T1Ca9uH8RXNxK0cNtFYIWTfIxjRGkU9jvYkhic9elaOpzWd 1e2jeGYs3itkm3hKBB054Awd3JPHHbv1Nvf2lxFE8l1GHic8swXccEZwfUHNQXN1YMLjyEtfPQqR I2AGzySCDkkc9Oc1hXq+1qOSVl2N6C9lG27NIGRIUiVEEvlHGAfLDDHH05/IGuNu9/2yfzNu/wAx t23pnPOK6Eahb7EjeWRfJkyXSdSHx9WLEHPTn07Vz126y3k8iHKtIzA+oJrEZ//Z",
>         "partyId":567907547,
>         "tmiCarrierName":"组织单元承运商4",
>         "tmiCarrierMobile":"13160822004",
>         "startShortAddress":"天津市",
>         "endShortAddress":"西安市",
>         "tmiBizTracks":[
>             {
>                 "tmiBizTrackId":63101,
>                 "tmiBizOrderNum":"9E489NOD17110600000011",
>                 "tmiBizWaybillNum":"",
>                 "waybillStatus":"到达",
>                 "status":"",
>                 "acceptTime":"",
>                 "acceptStation":"货物已到达【北京市-东城区】。",
>                 "operatorDetails":"",
>                 "contactTel":"",
>                 "currentWarehouseId":421,
>                 "nextWarehouseId":"",
>                 "remark":"",
>                 "inputManId":"",
>                 "inputMan":"",
>                 "inputDate":"2017-11-06 09:43:41",
>                 "currentWarehouseName":"",
>                 "currentCity":"",
>                 "nextWarehouseName":"",
>                 "nextCity":""
>             },
>             {
>                 "tmiBizTrackId":63091,
>                 "tmiBizOrderNum":"9E489NOD17110600000011",
>                 "tmiBizWaybillNum":"",
>                 "waybillStatus":"发车",
>                 "status":"",
>                 "acceptTime":"",
>                 "acceptStation":"货物已从【天津市-市辖县】发运。",
>                 "operatorDetails":"",
>                 "contactTel":"",
>                 "currentWarehouseId":561,
>                 "nextWarehouseId":"",
>                 "remark":"",
>                 "inputManId":"",
>                 "inputMan":"",
>                 "inputDate":"2017-11-06 09:43:25",
>                 "currentWarehouseName":"",
>                 "currentCity":"",
>                 "nextWarehouseName":"",
>                 "nextCity":""
>             },
>             {
>                 "tmiBizTrackId":63089,
>                 "tmiBizOrderNum":"9E489NOD17110600000011",
>                 "tmiBizWaybillNum":"",
>                 "waybillStatus":"取消发车",
>                 "status":"",
>                 "acceptTime":"",
>                 "acceptStation":"货物取消从【天津市-市辖县】发运。",
>                 "operatorDetails":"",
>                 "contactTel":"",
>                 "currentWarehouseId":561,
>                 "nextWarehouseId":"",
>                 "remark":"",
>                 "inputManId":"",
>                 "inputMan":"",
>                 "inputDate":"2017-11-06 09:43:12",
>                 "currentWarehouseName":"",
>                 "currentCity":"",
>                 "nextWarehouseName":"",
>                 "nextCity":""
>             },
>             {
>                 "tmiBizTrackId":63087,
>                 "tmiBizOrderNum":"9E489NOD17110600000011",
>                 "tmiBizWaybillNum":"",
>                 "waybillStatus":"发车",
>                 "status":"",
>                 "acceptTime":"",
>                 "acceptStation":"货物已从【天津市-市辖县】发运。",
>                 "operatorDetails":"",
>                 "contactTel":"",
>                 "currentWarehouseId":561,
>                 "nextWarehouseId":"",
>                 "remark":"",
>                 "inputManId":"",
>                 "inputMan":"",
>                 "inputDate":"2017-11-06 09:43:06",
>                 "currentWarehouseName":"",
>                 "currentCity":"",
>                 "nextWarehouseName":"",
>                 "nextCity":""
>             },
>             {
>                 "tmiBizTrackId":63075,
>                 "tmiBizOrderNum":"9E489NOD17110600000011",
>                 "tmiBizWaybillNum":"",
>                 "waybillStatus":"开单",
>                 "status":"",
>                 "acceptTime":"",
>                 "acceptStation":"【陈辉测试的网点名称】受理货物。",
>                 "operatorDetails":"",
>                 "contactTel":"",
>                 "currentWarehouseId":561,
>                 "nextWarehouseId":"",
>                 "remark":"",
>                 "inputManId":"",
>                 "inputMan":"",
>                 "inputDate":"2017-11-06 09:41:57",
>                 "currentWarehouseName":"",
>                 "currentCity":"",
>                 "nextWarehouseName":"",
>                 "nextCity":""
>             }
>         ]
>     },
>     "result":"success",
>     "msg":""
> }`    


