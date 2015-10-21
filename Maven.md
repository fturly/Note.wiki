http://maven.apache.org/install.html  
###Install in Linux
1.下载
```
apache-maven-3.3.3-bin.tar.gz
```
2.解压到特定目录
```
/home/hgd/Maven/apache-maven-3.3.3
```
3.设置环境变量
```
export MAVEN_HOME=/home/hgd/Maven/apache-maven-3.3.3
export PATH=$MAVEN_HOME/bin:$PATH
```
4.生效，验证
```
source /etc/profile
```

###Maven安装第三方JAR
例如安装google的kaptcha：  
1.pom.xml中配置如下：
```
<dependency>
	<groupId>com.google.code</groupId>
	<artifactId>kaptcha</artifactId>
	<version>2.3.2</version>
</dependency>
```
2.下载jar包，放在某个目录下，例如：
```
/home/hgd/tmp/kaptcha-2.3.2.jar
```
3.安装(要与pom.xml中配置的一致):
``` 
mvn install:install-file -Dfile=/home/hgd/tmp/kaptcha-2.3.2.jar -DgroupId=com.google.code -DartifactId=kaptcha -Dversion=2.3.2 -Dpackaging=jar
```
