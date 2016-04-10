###建立自己的VPN

工具：AWS的EC2实例，Shadowsocks

过程：

#####在EC2实例上安装shadowsocks:
```
apt-get install python-gevent python-pip
pip install shadowsocks
```
#####编写配置文件

服务器端：
```
vi /etc/shadowsocks.json
{
   "server_port":<你服务器上对外开放的端口，如8388>,
   "password":"<密码>",
   "timeout":300, 
   "method":"aes-256-cfb", 
   "fast_open": true
}

```
#####启动

`ssserver -c /etc/shadowsocks.json`

后台启动：`ssserver -c /etc/shadowsocks.json -d start`

开机启动：
```
sudo vim /etc/rc.local

在exit 0 前添加一行：
/usr/local/bin/ssserver –c /etc/shadowsocks/config.json
```
#####客户端：

LINUX：
```
mkdir local_ss && cd local_ss
vim docker-compose.yml

ss-aws-hgd:
  container_name: ss-aws-hgd
  image: vimagick/shadowsocks-libev
  net: host
  restart: always
  command: ss-local -s "<server ip>" -p <server port> -m aes-256-cfb -k <password> -b 0.0.0.0 -l 1082 --fast-open
```
WINDOWS:
```
待补充
```
