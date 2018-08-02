
# API1. 币种列表

* 用途：获取全部币种信息

* 请求URI  /apis/coin_list/v1/{secret_key}

* 请求方式 GET

* 请求参数 

    | 参数名称 | 参数类型 | 是否必须 |参数含义 | 备注 |
    | ---------| ---------| ---------| ---------|---------|  
    |   secret_key | String  | 是|API提供方给调用方的key|| 


* 返回结果  返回csv格式的数据

    | 参数名称 | 参数类型 | 参数含义 | 备注 |
    | ---------| ---------| ---------| ---------|  
    |   currency | String  | 币种全称|调用api时，使用该值做为查询参数|
    |   symbol | String  | 币种简称||


# API2. 交易所持有量占比

* 用途：获取全部币种某一天的交易所持有量占比(每天一条记录)

* 请求URI  /apis/exchange_holding/v1/{secret_key}/{date}

* 请求方式 GET

* 请求参数 

    | 参数名称 | 参数类型 | 是否必须 |参数含义 | 备注 |
    | ---------| ---------| ---------| ---------|---------|  
    |   secret_key | String  | 是|API提供方给调用方的key|| 
    |   date | String | 是|发生日期 | 日期对应的字符串，举例：”2018-06-12“| 


* 返回结果  返回csv格式的数据

    | 参数名称 | 参数类型 | 参数含义 | 备注 |
    | ---------| ---------| ---------| ---------|  
    |   date | String  | 发生日期|北京时间0点到24点的数据|
    |   currency | String  | 币种全称||
    |   exchange_holding_rate | Number  | 每天交易所持有量占比||



# API3. 新增交易数量

* 用途：获取全部币种某一天的新增交易数量(每天一条记录)

* 请求URI  /apis/new_transaction/v1/{secret_key}/{date}

* 请求方式 GET

* 请求参数 

    | 参数名称 | 参数类型 | 是否必须 |参数含义 | 备注 |
    | ---------| ---------| ---------| ---------|---------|  
    |   secret_key | String  | 是|API提供方给调用方的key|| 
    |   date | String | 是|发生日期 | 日期对应的字符串，举例：”2018-06-12“| 


* 返回结果  返回csv格式的数据

    | 参数名称 | 参数类型 | 参数含义 | 备注 |
    | ---------| ---------| ---------| ---------|  
    |   date | String  | 发生日期|北京时间0点到24点的数据|
    |   currency | String  | 币种全称||
    |   new_transaction_count | Number  | 每天新增交易数量||


# API4. 新增地址数量

* 用途：获取全部币种某一天的新增地址数量(每天一条记录)

* 请求URI  /apis/new_addr/v1/{secret_key}/{date}

* 请求方式 GET

* 请求参数 

    | 参数名称 | 参数类型 | 是否必须 |参数含义 | 备注 |
    | ---------| ---------| ---------| ---------|---------|  
    |   secret_key | String  | 是|API提供方给调用方的key|| 
    |   date | String | 是|发生日期 | 日期对应的字符串，举例：”2018-06-12“| 


* 返回结果  返回csv格式的数据

    | 参数名称 | 参数类型 | 参数含义 | 备注 |
    | ---------| ---------| ---------| ---------|  
    |   date | String  | 发生日期|北京时间0点到24点的数据|
    |   currency | String  | 币种全称||
    |   new_addr_count | Number  | 每天新增交易数量| |


# API5. 交易监控Top20

* 用途：获取全部币种某一天的交易监控Top20(每天一条记录)

* 请求URI  /apis/transaction_rank/v1/{secret_key}/{currency}/{date}

* 请求方式 GET

* 请求参数 

    | 参数名称 | 参数类型 | 是否必须 |参数含义 | 备注 |
    | ---------| ---------| ---------| ---------|---------|  
    |   secret_key | String  | 是|API提供方给调用方的key|| 
    |   currency | String  |是 | 通过币种列表API获取|| 
    |   date | String | 是|发生日期 | 日期对应的字符串，举例：”2018-06-12“| 


* 返回结果  返回csv格式的数据

    | 参数名称 | 参数类型 | 参数含义 | 备注 |
    | ---------| ---------| ---------| ---------|  
    |   date | String  | 发生日期|北京时间0点到24点的数据|
    |   currency | String  | 币种全称||
    |   from_addr | String  | 交易转出地址||
    |   to_addr | String  | 交易转入地址||
    |   token_transfer | Number  | 大额交易转账数量||


# API6. 交易所持有量占比

* 用途：获取全部币种某一天的交易所持有量占比(每小时一条记录)

* 请求URI  /apis/exchange_holding/h/v1/{secret_key}/{date}

* 请求方式 GET

* 请求参数 

    | 参数名称 | 参数类型 | 是否必须 |参数含义 | 备注 |
    | ---------| ---------| ---------| ---------|---------|  
    |   secret_key | String  | 是|API提供方给调用方的key|| 
    |   date | String | 是|发生日期 | 日期对应的字符串，举例：”2018-06-12“| 


* 返回结果  返回csv格式的数据

    | 参数名称 | 参数类型 | 参数含义 | 备注 |
    | ---------| ---------| ---------| ---------|  
    |   date | String  | 发生时间|北京时间0点到24点的数据|
    |   currency | String  | 币种全称||
    |   exchange_holding_rate | Number  | 每天交易所持有量占比||



# API7. 新增交易数量

* 用途：获取全部币种某一天的新增交易数量(每小时一条记录)

* 请求URI  /apis/new_transaction/h/v1/{secret_key}/{date}

* 请求方式 GET

* 请求参数 

    | 参数名称 | 参数类型 | 是否必须 |参数含义 | 备注 |
    | ---------| ---------| ---------| ---------|---------|  
    |   secret_key | String  | 是|API提供方给调用方的key|| 
    |   date | String | 是|发生日期 | 日期对应的字符串，举例：”2018-06-12“| 


* 返回结果  返回csv格式的数据

    | 参数名称 | 参数类型 | 参数含义 | 备注 |
    | ---------| ---------| ---------| ---------|  
    |   date | String  | 发生时间|北京时间0点到24点的数据|
    |   currency | String  | 币种全称||
    |   new_transaction_count | Number  | 每天新增交易数量||


# API8. 新增地址数量

* 用途：获取全部币种某一天的新增地址数量(每小时一条记录)

* 请求URI  /apis/new_addr/h/v1/{secret_key}/{date}

* 请求方式 GET

* 请求参数 

    | 参数名称 | 参数类型 | 是否必须 |参数含义 | 备注 |
    | ---------| ---------| ---------| ---------|---------|  
    |   secret_key | String  | 是|API提供方给调用方的key|| 
    |   date | String | 是|发生日期 | 日期对应的字符串，举例：”2018-06-12“| 


* 返回结果  返回csv格式的数据

    | 参数名称 | 参数类型 | 参数含义 | 备注 |
    | ---------| ---------| ---------| ---------|  
    |   date | String  | 发生时间|北京时间0点到24点的数据|
    |   currency | String  | 币种全称||
    |   new_addr_count | Number  | 每天新增交易数量| |


# API9. 交易监控Top20

* 用途：获取全部币种某一天的交易监控Top20(每小时一条记录)

* 请求URI  /apis/transaction_rank/h/v1/{secret_key}/{currency}/{date}

* 请求方式 GET

* 请求参数 

    | 参数名称 | 参数类型 | 是否必须 |参数含义 | 备注 |
    | ---------| ---------| ---------| ---------|---------|  
    |   secret_key | String  | 是|API提供方给调用方的key|| 
    |   currency | String  |是 | 通过币种列表API获取|| 
    |   date | String | 是|发生日期 | 日期对应的字符串，举例：”2018-06-12“| 


* 返回结果  返回csv格式的数据

    | 参数名称 | 参数类型 | 参数含义 | 备注 |
    | ---------| ---------| ---------| ---------|  
    |   date | String  | 发生时间|北京时间0点到24点的数据|
    |   currency | String  | 币种全称||
    |   from_addr | String  | 交易转出地址||
    |   to_addr | String  | 交易转入地址||
    |   token_transfer | Number  | 大额交易转账数量||


# API10. 大额转账提醒

* 用途：获取全部币种某一天的大额转账提醒信息

* 请求URI  /apis/trans_tips/v1/{secret_key}/{date}

* 请求方式 GET

* 请求参数 

    | 参数名称 | 参数类型 | 是否必须 |参数含义 | 备注 |
    | ---------| ---------| ---------| ---------|---------|  
    |   secret_key | String  | 是|API提供方给调用方的key|| 
    |   date | String | 是|发生日期 | 日期对应的字符串，举例：”2018-06-12“| 


* 返回结果  返回csv格式的数据

    | 参数名称 | 参数类型 | 参数含义 | 备注 |
    | ---------| ---------| ---------| ---------|  
    |   date | String  | 发生时间|北京时间0点到24点的数据|
    |   currency | String  | 币种全称||
    |   from_addr | String  | 交易转出地址||
    |   to_addr | String  | 交易转入地址||
    |   token_transfer | Number  | 大额转账token数量||
    |   usd_amount | Number  | 大额转账对应美元金额||
    |   from_exchange | String  | 转出交易所||
    |   to_exchange | String  | 转入交易所||


# API11. 交易所转入转出提醒

* 用途：获取全部币种某一天的交易所转入转出提醒信息

* 请求URI  /apis/exchanges_tips/v1/{secret_key}/{date}

* 请求方式 GET

* 请求参数 

    | 参数名称 | 参数类型 | 是否必须 |参数含义 | 备注 |
    | ---------| ---------| ---------| ---------|---------|  
    |   secret_key | String  | 是|API提供方给调用方的key|| 
    |   date | String | 是|发生日期 | 日期对应的字符串，举例：”2018-06-12“| 


* 返回结果  返回csv格式的数据

    | 参数名称 | 参数类型 | 参数含义 | 备注 |
    | ---------| ---------| ---------| ---------|  
    |   date | String  | 发生时间|北京时间0点到24点的数据|
    |   currency | String  | 币种全称||
    |   symbol | String  | 币种简称||
    |   inflow_count | String  | 冲币数量||
    |   inflow_usd_amount | String  | 冲币金额||
    |   outflow_count | Number  | 提币数量||
    |   outflow_usd_amount | Number  | 提币金额||


# 错误码说明

  API请求调用方输入的参数错误http response status统一返回400

  API服务端错误http response status统一返回500.

  






