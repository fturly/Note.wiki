1.生成随机日期：
```
select CONCAT(FLOOR(2013 + (RAND() * 3)),'-',LPAD(FLOOR(1 + (RAND() * 12)),2,0),'-',LPAD(FLOOR(1 + (RAND() * 28)),2,0))
```