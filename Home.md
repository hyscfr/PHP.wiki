# PHP简介
## PHP是什么？
PHP是一门运行在**服务器**上的语言<br/>
对比：javascript,html,css运行在**浏览器**上的语言
### 关于服务器环境
本地搭建服务器环境：LAMP Linux+apache+mysql+php<br/>
或  WAMP Window+apache+mysql+php<br/>
顾名思义：\
apache **服务器**\
mysql **数据库**\
php **后端语言**\
XAMPP **集成环境**
### 安装XAMPP
关于安装XAMPP的详细教程，请访问：\
XAMPP装好之后，默认的根站点在xampp/htdocs文件夹下面\
本地访问自己的服务器：在浏览器中输入localhost或127.0.0.1\
本地访问他人的服务器(局域网)：在浏览器中输入他人的服务器IP(防火墙必须是关闭状态)\
注：安装了apache之后，你的电脑就会变成服务器\
**检查php环境是否安装成功**\
在htdocs文件夹下新建一个index.php文件,输入以下代码：\
`<?php
   phpinfo();
 ?>
`



