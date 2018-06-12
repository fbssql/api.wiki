
# API1. 交易所持有量占比

* 用途：获取全部币种交易所持有量占比

* 请求URI  /v1/exchange/holding/rate/{secretKey}/{statDate}

* 请求参数 

    | 参数名称 | 参数类型 | 参数含义 | 备注 |
    | ---------| ---------| ---------| ---------|  
    |   secretKey | String  | API提供方给调用方的key|| 
    |   statDate | Long | 统计日期 | 日期对应的毫秒数，举例：”2018-06-12 10:12:39“对应的毫秒数是1528769559807| 


* 返回结果

    | 参数名称 | 参数类型 | 参数含义 | 备注 |
    | ---------| ---------| ---------| ---------|  
    |   stat_time | String  | 统计时间||
    |   currency_id | String  | 币种ID||
    |   symbol | String  | 币种symbol||
    |   exchange_holding_rate | String  | 交易所持有量占比||



