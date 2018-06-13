
# API1. 币种列表

* 用途：获取全部币种信息

* 请求URI  /apis/coin_list/v1/{secret_key}

* 请求参数 

    | 参数名称 | 参数类型 | 是否必须 |参数含义 | 备注 |
    | ---------| ---------| ---------| ---------|---------|  
    |   secret_key | String  | 是|API提供方给调用方的key|| 


* 返回结果  返回csv格式的数据

    | 参数名称 | 参数类型 | 参数含义 | 备注 |
    | ---------| ---------| ---------| ---------|  
    |   currency_id | String  | 币种ID||
    |   symbol | String  | 币种简称||


# API2. 交易所持有量占比

* 用途：获取全部币种某一天的交易所持有量占比

* 请求URI  /apis/exchange_holding/v1/{secret_key}/{happen_date}

* 请求参数 

    | 参数名称 | 参数类型 | 是否必须 |参数含义 | 备注 |
    | ---------| ---------| ---------| ---------|---------|  
    |   secret_key | String  | 是|API提供方给调用方的key|| 
    |   happen_date | String | 是|发生日期 | 日期对应的字符串，举例：”2018-06-12“| 


* 返回结果  返回csv格式的数据

    | 参数名称 | 参数类型 | 参数含义 | 备注 |
    | ---------| ---------| ---------| ---------|  
    |   happen_date | String  | 发生日期||
    |   currency_id | String  | 币种ID||
    |   exchange_holding_rate | String  | 交易所持有量占比||



# API3. 新增交易数量

* 用途：获取全部币种某一天的新增交易数量

* 请求URI  /apis/new_transaction/v1/{secret_key}/{happen_date}

* 请求参数 

    | 参数名称 | 参数类型 | 是否必须 |参数含义 | 备注 |
    | ---------| ---------| ---------| ---------|---------|  
    |   secret_key | String  | 是|API提供方给调用方的key|| 
    |   happen_date | String | 是|发生日期 | 日期对应的字符串，举例：”2018-06-12“| 


* 返回结果  返回csv格式的数据

    | 参数名称 | 参数类型 | 参数含义 | 备注 |
    | ---------| ---------| ---------| ---------|  
    |   happen_date | String  | 发生日期||
    |   currency_id | String  | 币种ID||
    |   new_transaction_count | Integer  | 新增交易数量||


# API4. 新增地址数量

* 用途：获取全部币种某一天的新增地址数量

* 请求URI  /apis/new_addr/v1/{secret_key}/{happen_date}

* 请求参数 

    | 参数名称 | 参数类型 | 是否必须 |参数含义 | 备注 |
    | ---------| ---------| ---------| ---------|---------|  
    |   secret_key | String  | 是|API提供方给调用方的key|| 
    |   happen_date | String | 是|发生日期 | 日期对应的字符串，举例：”2018-06-12“| 


* 返回结果  返回csv格式的数据

    | 参数名称 | 参数类型 | 参数含义 | 备注 |
    | ---------| ---------| ---------| ---------|  
    |   happen_date | String  | 发生日期||
    |   currency_id | String  | 币种ID||
    |   new_addr_count | Integer  | 新增交易数量||


# API5. 大额交易排行Top10

* 用途：获取全部币种某一天的大额交易排行Top10

* 请求URI  /apis/transaction_rank/v1/{secret_key}/{currency_id}/{happen_date}

* 请求参数 

    | 参数名称 | 参数类型 | 是否必须 |参数含义 | 备注 |
    | ---------| ---------| ---------| ---------|---------|  
    |   secret_key | String  | 是|API提供方给调用方的key|| 
    |   currency_id | String  |是 | 通过币种列表API获取|| 
    |   happen_date | String | 是|发生日期 | 日期对应的字符串，举例：”2018-06-12“| 


* 返回结果  返回csv格式的数据

    | 参数名称 | 参数类型 | 参数含义 | 备注 |
    | ---------| ---------| ---------| ---------|  
    |   happen_date | String  | 发生日期||
    |   currency_id | String  | 币种ID||
    |   from_addr | String  | 大额交易转出地址||
    |   to_addr | String  | 大额交易转入地址||
    |   token_transfer | Decimal  | 大额交易转账数量||






