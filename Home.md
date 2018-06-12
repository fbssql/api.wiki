
# API1. 交易所持有量占比

* 用途：获取全部币种某一天的交易所持有量占比

* 请求URI  /apis/exchange_holding/v1/1/{secretKey}/{statDate}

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



# API2. 新增交易数量

* 用途：获取全部币种某一天的新增交易数量

* 请求URI  /apis/new_transaction/v1/2/{secretKey}/{statDate}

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
    |   new_transaction_count | Integer  | 新增交易数量||


# API3. 新增地址数量

* 用途：获取全部币种某一天的新增地址数量

* 请求URI  /apis/new_addr/v1/3/{secretKey}/{statDate}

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
    |   new_addr_count | Integer  | 新增交易数量||


# API4. 大额交易排行Top10

* 用途：获取全部币种某一天的大额交易排行Top10

* 请求URI  /apis/transaction_rank/v1/4/{secretKey}/{statDate}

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
    |   from_addr | String  | 大额交易转出地址||
    |   to_addr | String  | 大额交易转入地址||
    |   token_transfer | Decimal  | 大额交易转账数量||


# API5. 钱包占比排行Top10

* 用途：获取全部币种某一天的钱包占比排行Top10

* 请求URI  /apis/holding_rank/v1/5/{secretKey}/{statDate}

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
    |   addr | String  | 钱包地址||
    |   token_count | Decimal  | 持有量||
    |   holding_rate | String  | 持有量占比||




