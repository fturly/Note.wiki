####安装
step 1 下载 解压

step 2 在/usr/local/bin下  
1. 将解压目录/bin/node文件 复制到该目录下（不要建立软链接）  
2. 在该目录下建立npm软链接 指向解压目录下的bin目录下的npm（或者将解压目录下的lib下的node_modules目录复制到/usr/local/lib下，然后将npm命令指向node_modules/npm/bin/npm-cli.js*）

####升级  
step 1 安装n模块
```
sudo npm install -g n
sudo n --help
```
step 3 升级
```
n stable
```

####安装cnpm
sudo npm install cnpm -g --registry=https://registry.npm.taobao.org
