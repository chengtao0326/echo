# Coin Pc

加密货币api：m.xmex.cc    移动端
            www.xmex.cc     web
            admin.xmex.cc    后 台
管理账号：admin/123456
前端测试账号：test01/123456

# 需要后端修改：
1.websocket链接异常 需要后端排查  web&h5 ws://www.xmex.cc/ws/coin/30和wss://www.xmex.cc/ws/coin/30都不行
2.秒合约交易秒数选项基数太大，选项改成：30s15％-60s20％-120s30％-180s50％-300s70％-360s75％-450s80％-600s90％ web&h5   具体配置在这个接口/api/period/list
3.充值和提现 币种选项添加【USDC】 web&h5  https://m.xmex.cc/api/common/getAllSetting这个字段ASSET_COIN和WITHDRAWAL_CHANNEL_SETTING增加USDC  t_app_language该字段去掉中文简体 将中文繁体的图标 改成tw的
4.K线增加  一天，一周，一个月 web&h5  目前前端已增加  后台无数据返回 https://www.xmex.cc/api/kline 
参数：一天{"symbol":"btc","interval":"ONE_DAY","limit":1000,"market":"binance"}、一周 {"symbol":"btc","interval":"ONE_WEEK","limit":1000,"market":"binance"} 一月 {"symbol":"btc","interval":"ONE_MON","limit":1000,"market":"binance"}
5.添加一个平台【白皮书】 web端  需要后台把白皮书配置的pdf 提供一个pdf的可访问的绝对路径地址