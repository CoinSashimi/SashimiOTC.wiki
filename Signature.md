### MD5签名

所有需要验签的字段以ASCII值升序排列,从首位开始比较首位相等则比较下一位，依次类推

签名串拼接示例：
<pre><code>
key为MD5密码 (secret：********************) 注:字段排序之后,最后加上key,进行签名;以下为示例值,具体签名字段,请看文档;

accessToken=1546412388722&loginPass=ag9Ka+MiF+jTRof2PD1rtw==&mobile=UtYTuYpyk9IWYtUbdxdo+g==&verifyCode=123456&key=iaM43PnzzfY6Xdeo

生成代签名串:

 public static final String getOTCPreSignStr(Map data, String secret) {
    Map<String, String> treeMap = new TreeMap<>(data);
    StringBuilder sb = new StringBuilder();
    treeMap.forEach((k, v) -> {
      if (!"sign".equals(k) && null != v) {
        sb.append("&" + k + "=" + v);
      }
    });
    sb.append("&key=" + secret);
    return sb.toString().substring(1);
  }

签名:

public final static String MD5OTC(String s) {
    char hexDigits[] = {'0', '1', '2', '3', '4', '5', '6', '7', '8', '9', 'a', 'b', 'c', 'd', 'e', 'f'};
    try {
      byte[] btInput = s.getBytes("UTF-8");
      // 获得MD5摘要算法的 MessageDigest 对象
      MessageDigest mdInst = MessageDigest.getInstance("MD5");
      // 使用指定的字节更新摘要
      mdInst.update(btInput);
      // 获得密文
      byte[] md = mdInst.digest();
      // 把密文转换成十六进制的字符串形式
      int j = md.length;
      char str[] = new char[j * 2];
      int k = 0;
      for (int i = 0; i < j; i++) {
        byte byte0 = md[i];
        str[k++] = hexDigits[byte0 >>> 4 & 0xf];
        str[k++] = hexDigits[byte0 & 0xf];
      }
      return new String(str);
    } catch (Exception e) {
      e.printStackTrace();
      return null;
    }
  }

</code></pre>