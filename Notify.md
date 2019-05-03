### 1，该接口需要接入方实现, 作用是用于接收 异步订单状态更新通知

<table>
<thead>
<tr>
<th>参数名</th>
<th>参数类型</th>
<th>参数含义</th>
<th>是否签名</th>
<th>签名前是否加密(默认为否)</th>
</tr>
</thead>
<tbody>
<tr>
<td>tradeNo</td>
<td>String</td>
<td>商户订单号</td>
<td>Y</td>
<td>-</td>
</tr>
<tr>
<td>orderNo</td>
<td>String</td>
<td>平台订单号</td>
<td>Y</td>
<td>-</td>
</tr>
<tr>
<td>amount</td>
<td>String</td>
<td>订单金额</td>
<td>Y</td>
<td>-</td>
</tr>
<tr>
<td>quantity</td>
<td>String</td>
<td>usdt数量</td>
<td>Y</td>
<td>-</td>
</tr>
<tr>
<td>offerOrderNo</td>
<td>String</td>
<td>币商挂单单号</td>
<td>Y</td>
<td>-</td>
</tr>
<tr>
<td>type</td>
<td>String</td>
<td>交易类型, buy:买, sell:卖</td>
<td>Y</td>
<td>-</td>
</tr>
<tr>
<td>userId</td>
<td>String</td>
<td>用户id</td>
<td>Y</td>
<td>-</td>
</tr>
<tr>
<td>status</td>
<td>String</td>
<td>订单状态, 0:未付款, 1:待放币, 2:完成, 3:取消, 4:申述中</td>
<td>Y</td>
<td>-</td>
</tr>
<tr>
<td>msg</td>
<td>String</td>
<td></td>
<td>Y</td>
<td>-</td>
</tr>
<tr>
<td>operSysType</td>
<td>String</td>
<td>终端操作系统类型, "ios" 或 "Android"</td>
<td>Y</td>
<td>-</td>
</tr>
<tr>
<td>rate</td>
<td>String</td>
<td>汇率, 钻石币对USDT</td>
<td>Y</td>
<td>-</td>
</tr>
<tr>
<td>createTime</td>
<td>String</td>
<td>订单创建时间</td>
<td>Y</td>
<td>-</td>
</tr>
<tr>
<td>endTime</td>
<td>String</td>
<td>订单结束时间</td>
<td>Y</td>
<td>-</td>
</tr>
<tr>
<td>sign</td>
<td>String</td>
<td>签名(secret与下单时的相同)</td>
<td>-</td>
<td>-</td>
</tr>
</tbody>
</table>

### 2，通知方法为POST
<pre><code>
js: $.post({
    url: url,                     // 接入方申请接入时提供的url, 或者下单时的payNotifyUrl参数, 优先使用payNotifyUrl参数
    contentType: 'application/json; charset=UTF-8',
    data: JSON.stringify(data)    // data如下
})

格式内容为JSON
{
    "tradeNo": "123123156",
    "customerOrderNo": "1d45ea41d54415",
    "amount": "20",
    "quantity": "2.51",
    "offerOrderNo": "785841552",
    "type": "sell",
    "userId": 4d51a4d415ae41d5,
    "status": "2",
    "msg": ,
    "operSysType": "ios",
    "rate": "0.2",
    "createTime": "",
    "endTime": ""
    "sign": "1sd5a151sd51a5d1a4d1a45wdqa"
}
</code></pre>

### 3，返回结果 示例
<pre><code>
成功
{
    "status": "success"
}

异常
{
    "status": "fail"
}
</code></pre>