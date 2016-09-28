# 1.首先按照Postgresql安装指南一文配置好自己本地的数据库
# 2.配置好后，运行Django以下命令，会自动进行数据库的同步和数据库表的创建：
## 1）./manage.py makemigrations bxgcloud  //数据库表的创建
## 2）./manage.py migrate   //进行models.py模块中，数据库表域的具体更新和同步
## 3）同步成功后，可以进入数据库查看，会看到数据库中已经自己建立好了和model对应的数据库表
## 4）之后创建django后台的超级用户，这样子就可以登陆到django后台(0.0.0.0:8080/admin)查看数据库表的具体UI显示和管理了
##    命令如下：
##           ./manage.py createsuperuser
##    之后会要你输入用户名和密码,注意：邮箱可以选择不填，当然填了也没关系，反正没什么卵用
# 3.django项目的启动:
##   输入以下命令：./manage.py runserver 0.0.0.0:8080  （调试模式下，一般用这个地址）

# 注：有问题随时群内交流