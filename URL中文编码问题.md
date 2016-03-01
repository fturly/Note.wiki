####浏览器前端编码：
1. Get请求中，参数是放在URL中进行传输的，如果URL中存在中文等其他非ASCII码字符，那么浏览器会将这些字符进行编码。  
2. 不同的浏览器使用的编码字符集不同（通常是本地字符集），具有不确定性，所以我们可以手动进行编码（见下面的URL编码方式）。
3. 对于POST请求，例如form表单post提交，编码方式与页面中的<head>中的<meta>标签的设置相同：
```
<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
```
####服务器端解码：
1. 对于Get请求，正确的解码方式有两种：
```
<1> 在tomcat（或其他容器）中配置解码字符集，如：URIEncoding='utf-8'，这样我们拿到的就是已解码的字符；
<2> 未在tomcat中配置，那么默认的解码字符集是'iso-8859-1'，那么我们在程序中应该重新解码：
new String(request.getParameter("name").getBytes("iso-8859-1"),"客户端指定的URL encode编码方式")
```
2. 对于Post请求：
```
<1> 如果在请求头中设置了编码字符集（如在meta标签中设置了），那么request.getCharacterEncoding()!=NULL;那么服务器可以正确解码；
<2> 如果没有设置该请求头，那么request.getCharacterEncoding()==NULL，此时可以用request.setCharacterEncoding('utf-8')进行设置;
<3> 即使请求头中设置了（request.getCharacterEncoding()!=NULL），你也可以重新设置。
以上逻辑一般统一设置（过滤器），下面是org.springframework.web.filter.CharacterEncodingFilter的源码：
if (this.encoding != null && (this.forceEncoding || request.getCharacterEncoding() == null)) {
	request.setCharacterEncoding(this.encoding);
	if (this.forceEncoding) {
		response.setCharacterEncoding(this.encoding);
	}
}
<4> 如果以上都没有设置，那么按默认的字符集（iso-8859-1）解码；
```

##### URL编码转换：escape()、encodeURI()、encodeURIComponent()
```
escape() 方法：
该方法不会对 ASCII 字母和数字进行编码，也不会对下面这些 ASCII 标点符号进行编码： - _ . ! ~ * ' ( ) 。

encodeURI() 方法：
该方法不会对 ASCII 字母和数字进行编码，也不会对这些 ASCII 标点符号进行编码： - _ . ! ~ * ' ( ) 。
该方法的目的是对 URI 进行完整的编码，因此对以下在 URI 中具有特殊含义的 ASCII 标点符号，encodeURI() 函数是不会进行转义的：;/?:@&=+$,#

encodeURIComponent() 方法： 
该方法不会对 ASCII 字母和数字进行编码，也不会对这些 ASCII 标点符号进行编码： - _ . ! ~ * ' ( ) 。
其他字符（比如 ：;/?:@&=+$,# 这些用于分隔 URI 组件的标点符号），都是由一个或多个十六进制的转义序列替换的。

encodeURIComponent() 函数 与 encodeURI() 函数的区别之处：
前者假定它的参数是 URI 的一部分（比如协议、主机名、路径或查询字符串），因此 encodeURIComponent() 函数将转义用于分隔 URI 各个部分的标点符号。


总结：
通过对三个函数的分析，我们可以知道：escape()除了 ASCII 字母、数字和特定的符号外，对传进来的字符串全部进行转义编码，因此如果想对URL编码，最好不要使用此方法。
而encodeURI() 用于编码整个URI，因为URI中的合法字符都不会被编码转换。encodeURIComponent方法在编码单个URIComponent（指请求参数）应当是最常用的，它可以讲参数中的中文、特殊字符进行转义，而不会影响整个URL。

 
```