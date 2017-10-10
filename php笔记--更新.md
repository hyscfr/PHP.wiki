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
**检查php环境是否安装成功**\
在htdocs文件夹下新建一个index.php文件,输入以下代码：\
`<?php
   phpinfo();
 ?>
`\
注：1、安装了apache之后，你的电脑就会变成服务器\
2、apache默认配置入口文件  index.php  index.html (自动默认运行了这个文件)
### PHP的标记
1、标准标记模式：\
`<?php
 //php代码
?>
`\
2、段标记模式：\
`<?
 //php代码
?>
`\
3、脚本风格的标记\
`<script language="php">
  //php代码
 </script>
`\
**注释:**\
单行注释`//`\
多行注释：`/*
*/`\
**命名规范:**\
1、标识符只能由字母、数字、下划线组成；\
2、标识符可以由一个或者多个字符组成，必须是字母或下划线开头；\
3、当标识符用作变量名的时候区分大小写；\
4、当标识符由多个单词组成，要以下划线分割，例：my_name
## 变量与常量
### 变量
定义变量：$\
输出语句：\
1、echo 用来输出基本的数据类型\
2、var_dump() 用来输出复合的数据类型，例如：Object Array\
例如：
`<?php
  $name="狗子";
  $age=18;
  echo $name;
  echo $age;
?>`\
### 常量
1、const关键字\
例：`const PAI=3.14;`\
2、define()函数定义常量\
例：`define("PAI",3.14);`
## 数据类型
**布尔型：**`$flag=true;`\
**整型：**`$number=18;`\
**浮点型：**$fnumber=12.22;\
**字符串型：**$str="哈哈哈";\
**单引号和双引号的区别?**\
`<?php
  $name="狗子";
  $age=18;
  echo "我叫$name,我今年$age 岁";//返回我叫狗子，我今年18岁
  echo '我叫$name,我今年$age 岁';//返回我叫$name，我今年$age岁
?>\
`
注：**双引号能够识别字符串里面的变量，单引号不能识别里面的变量**\
对比：javascript中不管单引号还是双引号都无法识别里面的变量，需要用+连接，而php中，拼接用.\
