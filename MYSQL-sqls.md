####Ubuntu下安装与配置：
[MySQL安装指南](http://wiki.ubuntu.org.cn/MySQL%E5%AE%89%E8%A3%85%E6%8C%87%E5%8D%97)


####SQL
1.生成随机日期：
```
select CONCAT(FLOOR(2013 + (RAND() * 3)),'-',LPAD(FLOOR(1 + (RAND() * 12)),2,0),'-',LPAD(FLOOR(1 + (RAND() * 28)),2,0))
```