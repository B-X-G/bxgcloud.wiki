### 1.requirements.txt里面已经有了，直接下载就可以
### 2.查看方法：hostlocal:8080/docs
### 3.有个问题需要进行本地修改，因为不然的话会出现一个小error(虽然不影响使用)
* 更改方法：
1. vi /usr/local/lib/python2.7/dist-packages/rest_framework_swagger/static/rest_framework_swagger/init.js
* 将 
* var settings = {
*     url: window.location.pathname + '?format=openapi',
*     validatorUrl: undefined, # 添加此行