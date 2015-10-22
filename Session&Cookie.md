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
  4.  在服务器端，可以使用response.encodeURL(...)来将jsessionid放在url中；
  5.  如果要手动在URL上附加jsessionid，注意：
**jsessionid跟一般的url参数传递方式是不同的，不是作为参数跟在"？"后面，而是紧跟在url后面用"；"来分隔。**
这样在用户禁用cookie的时候我们也可以传递jsessionid来使用session了，
只不过需要每次都把jseesionid作为参数跟在url后面传递。
那这样岂不是很麻烦，每次请求一个url都要判断cookie是否可用，
如果禁用了cookie，还要从url里解析出jsessionid，然后跟在处理完后转到的url后面，以保持jsessionid的传递。
这些问题sun当然已经帮我们想到了。
所以提供了2个方法来使事情变得简单：response.encodeURL()和response.encodeRedirectURL()。
这2个方法会判断cookie是否可用，如果禁用了会解析出url中的jsessionid，并连接到指定的url后面，如果没有找到jessionid会自动帮我们生成一个。
至于为什么要有2个方法？这2个方法有什么不同？google了一下，说是这2个方法在判断是否要包含jsessionid的逻辑上会稍有不同。
在调用HttpServletResponse.sendRedirect前，应该先调用encodeRedirectURL()方法，否则可能会丢失Sesssion信息。
这2个方法的使用方法如：response.sendRedirect(response.encodeURL("/myapp/input.jsp"));。
如果cookie没有禁用，我们在浏览器地址栏中看到的地址是这样的：/myapp/input.jsp，如果禁用了cookie，我们会看到：/myapp/input.jsp;jsessionid=73E6B2470C91A433A6698C7681FD44F4。
所以，我们在写web应用的时候，为了保险起见，应该在程序里的每一个跳转url上都使用这2个方法，来保证session的可用性。