```
vim core/sys_config.php  # edit VERSION
git commit -a -m bump
git tag -a -m "release reason" v1.2.3
git push origin --tags
```