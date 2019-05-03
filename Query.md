### 1，查询请求参数 GET /api/query

<table>
<thead>
<tr>
<th>参数名</th>
<th>参数类型</th>
<th>示例值</th>
<th>参数含义</th>
<th>是否签名</th>
<th>签名前是否加密(默认为否)</th>
</tr>
</thead>
<tbody>
<tr>
<td>customerOrderNo</td>
<td>String</td>
<td>no_1547108859849</td>
<td>接入方生成的订单号, 要确保唯一性</td>
<td>是</td>
<td></td>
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
<td>customerUserId</td>
<td>String</td>
<td>接入方用户id</td>
<td></td>
<td>是</td>
<td></td>
</tr>
<tr>
<td>osType</td>
<td>String</td>
<td>用户操作系统类型</td>
<td>安卓:Android, 苹果:ios</td>
<td>是</td>
<td></td>
</tr>
<tr>
<td>timestamp</td>
<td>String</td>
<td>1551854095352</td>
<td>13位时间戳</td>
<td>是</td>
<td></td>
</tr>
<tr>
<td>sign</td>
<td>String</td>
<td>c34b649d7de35b2e516efcf298ae063a</td>
<td>签名值</td>
<td>-</td>
<td></td>
</tr>
</tbody>
</table>

### 2，查询请求示例
http://18.179.30.220:5000/api/query?apiKey=_3GfeyVF0SgzGLWVCh0Xvw==&customerOrderNo=no_1556839032744&customerUserId=123456&merchantKey=01D9X10FVM4VFY463MTDYF1YYQ&osType=Android&timestamp=1556839034721&sign=e67ce2a5e2c51148a0048c34c02181d1

### 3，查询返回示例
<pre><code>
JSON 结构:

{ customerOrderNo: 'no_1556902794559',
  orderNo: '99110190504005955000017',
  amount: '10.0200000',
  quantity: '1.6399345',
  traderOrderNo: '90005190425174412002413',
  type: 'buy',
  status: '0',
  operSysType: 'Android',
  rate: '6.1100000',
  createTime: '1556902795028',
  endTime: '1556902796216' 
}
</code></pre>