[postgresql入门指南](http://www.ruanyifeng.com/blog/2013/12/getting_started_with_postgresql.html)  
### 1.安装postgreSQL：###
### sudo apt-get install postgresql###
***


### 2.检测是否安装成功：###
### sudo su postgres     // 切换到Linux的postgres用户下###
### psql postgres        // 登陆到postgresql###
### 之后可以看到postgresql的版本号说明安装成功了###
***


### 3.设置登陆数据库超级用户(postgres)密码：###
### 在登陆成功的页面下输入如下：###
### ALTER USER postgres with PASSWORD ‘postgres’；   // 此时你数据库密码为 postgres###
***


### 4.添加项目定义的用户和数据库：###
### 1)添加新用户：###
### creatuser -drSP bxgcloud   // 按提示输入密码密码为：bxgcloud###
### 2)创建一个属于项目的数据库，数据库名称统一为：bxgcloud###
### createdb -O bxgcloud bxgcloud###
***


### 5.因为django跟postgresql连接的话需要含有psycopg2包(具体什么作用，忘记了，可自行google)###
### 下载步骤：###
### 1)sudo apt-get install python-psycopg2###
### 2)sudo apt-get install libpq-dev###
***


## 注：之后启动django项目的时候，有问题直接讨论组交流##




