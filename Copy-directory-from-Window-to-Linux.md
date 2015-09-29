####改变目录和文件的权限
```
chmod 755 $(find example/ -type d)
chmod 664 $(find example/ -type f)
```