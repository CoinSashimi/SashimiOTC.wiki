### MD5签名

所有需要验签的字段以ASCII值升序排列,从首位开始比较首位相等则比较下一位，依次类推

签名串拼接示例：
<pre><code>
key为MD5密码 (secret：********************) 注:字段排序之后,最后加上key,进行签名;以下为示例值,具体签名字段,请看文档;

const g_url  = " http://18.179.30.220:5000/api/"
function sortedMap(myMap){
  let keys = Object.keys(myMap);
  keys.sort()
  return keys
}

function gettimestamp()  {
  const timestamp = moment().valueOf();
  return timestamp;
}

function buildBuyRequest()  {
	let timestamp = gettimestamp();
	let fieldsMap =  new Map();
	fieldsMap["customerOrderNo"] = "no_" + timestamp;
	fieldsMap["apiKey"] = g_apiKey;
	fieldsMap["type"] = "buy";
	fieldsMap["amount"] = "10";
	fieldsMap["customerUserId"] = g_customerUserId;
	fieldsMap["osType"] = "Android";
	fieldsMap["timestamp"] = timestamp;
	fieldsMap["platform"] = g_platform;
	fieldsMap["notifyUrl"] = g_notifyUrl;
	fieldsMap["merchantKey"] = g_merchantKey;

	return fieldsMap
}

//sort
function getSign(mapRequest)  {
	let requestStr = ""
	let keys = sortedMap(mapRequest)
        keys.forEach((key,index) => {
        if (index == 0) {
			requestStr += key + "=" + mapRequest[key]
		} else {
			requestStr += "&" + key + "=" + mapRequest[key]
		}
  });
  //console.log('getsign', requestStr, keys)
	return requestStr
}

function getMD5(text )  {
	text += "&key=" + g_secret
	return crypto.createHash('md5').update(text).digest("hex")
}

async function testBuy() {
	console.log("buyOrder Test ------------------ Begin")
	let buy = buildBuyRequest()
	let buyStr = getSign(buy)
	let urlBuy = g_url + "buy?" + buyStr + "&sign=" + getMD5(buyStr)
	console.log(urlBuy)
	const res = await axios.get(urlBuy);

	if (res.status == 200) {  
	  	console.log('Get the result success',res.data);        
	} else {
		console.log('Get the result err',res.body);   
	}

	console.log("buyOrder Test ------------------ End")	
}
</code></pre>