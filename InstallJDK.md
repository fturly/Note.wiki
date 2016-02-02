###Ubuntu
####下载JDK
1. 下载 [jdk-8u60-linux-x64.tar.gz](http://download.oracle.com/otn-pub/java/jdk/8u60-b27/jdk-8u60-linux-x64.tar.gz)
2. 解压到指定文件夹
```
sudo mkdir /usr/lib/jdk
sudo tar -xzvf jdk-8u60-linux-x64.tar.gz -C /usr/lib/jdk/
```
####设置Java环境变量
`sudo gedit /etc/profile`,在文件的最后面增加：
```
export JAVA_HOME=/usr/lib/jdk/jdk1.8.0_60
export JRE_HOME=/usr/lib/jdk/jdk1.8.0_60/jre
#export PATH=$JAVA_HOME/bin:$JAVA_HOME/jre/bin:$PATH （与下面的切换冲突，不加）
export CLASSPATH=$CLASSPATH:.:$JAVA_HOME/lib:$JAVA_HOME/jre/lib
```
####设置为系统默认JDK
```
sudo update-alternatives --install /usr/bin/java java /usr/lib/jdk/jdk1.8.0_60/bin/java 300
sudo update-alternatives --install /usr/bin/javac javac /usr/lib/jdk/jdk1.8.0_60/bin/javac 300
sudo update-alternatives --config java
sudo update-alternatives --config javac
```
####检测是否成功
`java -version`
###Windows