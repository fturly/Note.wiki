####安装
step 1 下载 解压

step 2 在/usr/local/bin 下建立软链接 指向解压目录下的bin目录下的相应命令

####升级  
step 1 安装n模块
`sudo npm install -g n`
step 2 在/usr/local/bin下建立n的软链接
```
ls -s node解压目录/bin/n /usr/local/bin/n
sudo n --help
```
step 3 升级
```
n stable
```

####安装cnpm
sudo npm install -g cnpm
