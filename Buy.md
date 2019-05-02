### 请求参数 GET /api/buy
<table>
<thead>
<tr>
<th>参数名</th>
<th>参数类型</th>
<th>示例值</th>
<th>参数含义</th>
<th>是否签名</th>
</tr>
</thead>
<tbody>
<tr>
<td>tradeNo</td>
<td>String</td>
<td>no_1547108859849</td>
<td>接入方生成的订单号, 要确保唯一性</td>
<td>是</td>

</tr>
<tr>
<td>apiKey</td>
<td>String</td>
<td>tradingchain</td>
<td>接入方申请的apiKey</td>
<td>是</td>
<td></td>
</tr>
<tr>
<td>type</td>
<td>String</td>
<td>buy</td>
<td>订单类型, 固定为buy</td>
<td>是</td>

</tr>
<tr>
<td>amount</td>
<td>String</td>
<td>100</td>
<td>订单金额</td>
<td>是</td>
<td></td>
</tr>
<tr>
<td>userId</td>
<td>String</td>
<td>接入方用户id</td>
<td>是</td>
<td></td>

</tr>
<tr>
<td>operSysType</td>
<td>String</td>
<td>用户操作系统类型</td>
<td>安卓:Android, 苹果:ios</td>
<td>是</td>
<td></td>
</tr>
<tr>
<td>timeStamp</td>
<td>String</td>
<td>1551854095352</td>
<td>13位时间戳</td>
<td>是</td>
<td></td>
</tr>
<tr>
<td>platform</td>
<td>String</td>
<td>xx</td>
<td>接入方申请的platform</td>
<td>是</td>

</tr>
<tr>
<td>payNotifyUrl</td>
<td>String</td>
<td><a href="http://example.com/notify" rel="nofollow">http://example.com/notify</a></td>
<td>接入方的支付通知地址, 在url encode操作之前签名</td>
<td>是</td>
<td></td>
</tr>
<tr>
<td>bcMerchantPublicKey</td>
<td>String</td>
<td>GCNPSEFPRJNYVC5EZUGXWEQRBZMTEGXDZB2WVJ2FGIIZYJSSWYYAMEFU</td>
<td>平台商户的账户</td>
<td>是</td>

</tr>
<tr>
<td>sign</td>
<td>String</td>
<td>c34b649d7de35b2e516efcf298ae063a</td>
<td>签名值</td>
<td>-</td>

</tr>
</tbody>
</table>

### 请求示例
