###未整理
####Cookie
属性：  
+  xxx=xxx：cookie的名字和值
+  domain=xxx：cookie的域，
+  path=xxx：cookie的路径
+  max-age=xxx：存在时间（原expires属性）
  1.  不设置（默认为-1）：默认是会话级别，浏览器关闭后cookie失效；
  2.  设置正数：在该正数秒后失效，无论浏览器关闭与否；
  3.  设置为0：删除该cookie。
+  以上几个属性在document.cookie的设置方法
  <div>
    <pre>
function setCookie(sName, sValue, oExpires, sPath, sDomain, bSecure) {
	var sCookie = sName + "=" + encodeURIComponent(sValue);
	if (oExpires) {
		sCookie += "; expires=" + oExpires.toGMTString();
	}
	if (sPath) {
		sCookie += "; path=" + sPath;
	}
	if (sDomain) {
		sCookie += "; domain=" + sDomain;
	}
	if (bSecure) {
		sCookie += "; secure";
	}
	document.cookie = sCookie;
}
    </pre>
  </div>
+  secure:只会在https下被传输;设置方法是直接添加该关键字
+  http-only：设置了该属性后，通过js获取不到。
+  web服务器在cookie中设置的“JSESSIONID”，在document.cookie中获取不到，这是因为设置了Http-Only的属性。

####session
+  session与cookie都是用来临时存储部分用户的信息的；
+  cookie存储在浏览器中；
+  session存储在服务器上；
+  当客户第一次连接到服务器时，服务器为其建立一个session对象，并分配给客户一个唯一的标识（sessionID），以后客户每一次请求都要将这个标识一起提交。服务器根据这个特定的标识找到特定的session对象，读取或者记录用户的信息。
+  基于上一条的原因，在浏览器向服务器发送请求时，sessionId的存放方式有两种：
  1.  浏览器没有禁止cookie，则存放于cookie中；
  2.  浏览器禁止cookie，可以将session的id放在请求的URL中。
+  JSESSIONID  
  1.  在servlet规范中，用于会话跟踪的Cookie的名字是JSESSIONID，url重写机制中传递session id的参数名称为：jsessionid；
  2.  Tomcat默认将session的ID值，以“JSESSIONID”的名字存放于Cookie中，可以改变配置：  
```<Context path="" docBase="" reloadable="false" sessionCookiePath="/" sessionCookieName="自定义"/>```
  3.  若Cookie被禁用，可以通过URL重写的方式来传递session的ID。
  4.  在服务器端，可以使用response.encodeURL(...)或response.encodeRedirectURL(..)来将jsessionid放在url中；
  5.  如果要手动在URL上附加jsessionid，注意：
**jsessionid跟一般的url参数传递方式是不同的，不是作为参数跟在"？"后面，而是紧跟在url后面用"；"来分隔。**
+  Session劫持攻击