## 1.安装proxychain-ng
--https://github.com/rofl0r/proxychains-ng  
--下载源码，编译，安装  
```
    ./configure --prefix=/usr --sysconfdir=/etc
    make
    make install
```
##2.修改proxychains的配置文件
在最后的【ProxyList】上面一行加入：`localnet 172.16.0.0/255.240.0.0`
在文件末尾加入：`socks5 172.17.42.1 1080`
```
localnet 172.16.0.0/255.240.0.0
[ProxyList]
# add proxy here ...
# meanwile
# defaults set to "tor"
socks5  172.17.42.1 1080
```


##3.修改docker-compose.yml
修改albicilla-setup项目下的docker-compose.yml文件：  
修改api-v4的配置：
```
api-v4:
  container_name: api-v4
  image: node:0.10
  restart: always
  privileged: true
  links:
    - proxy
    - rest
  environment:
    - NODE_LOGGING=debug
    - PORT=3050
    - VIRTUAL_HOST=api_v4.albicilla.com
    - VIRTUAL_PORT=3050
  ports:
    - "3050:3050"
  volumes:
    - ../albicilla-api-v4/:/myapp:ro
    - /usr/bin/proxychains4:/usr/bin/proxychains4
    - /usr/lib/libproxychains4.so:/usr/lib/libproxychains4.so
    - /etc/proxychains.conf:/etc/proxychains.conf
  working_dir: /myapp
  command: proxychains4 node app.js
```
##4.连接ansible
`ssh ansible@ansible.tradesparq.com -D 0.0.0.0:1080`
##5.修改albicilla-api-v4的配置文件
+  修改solor服务器地址为10.0.3.10
+  将下面一行注释掉：
```
//endpoint: new AWS.Endpoint('http://192.168.11.100:8000')
```
##6.重启docker
在albicilla-setup项目下运行：  
```
docker-compose stop
docker-compose rm -f
docker-compose up -d
docker-compose start
```
