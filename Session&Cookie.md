###未整理
####session与cookie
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