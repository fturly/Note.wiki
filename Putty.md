使用时先要确保要链接的服务器安装了sshd服务  即ssh服务器端

安装方法：
sudo apt-get install openssh-server

查看：
sudo service ssh status

ps -aux|grep sshd