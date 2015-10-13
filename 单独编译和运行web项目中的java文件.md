1.编译：
暂时不知这样编译引用第三方jar的类；用eclipse编译的。  
2.运行：  
项目目录：  
project  
--WebRoot\  
----META-INF\  
----WEB-INF\  
------classes\  
--------cn\  
--------test\  
----------TestAbc.class  
------lib\  

在classes下运行test包中的TestAbc.class:
```
cd classes
java -Djava.ext.dirs=../lib test.TestAbc
```
