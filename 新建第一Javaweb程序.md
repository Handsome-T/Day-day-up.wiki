
[新建第一Javaweb程序](https://www.jianshu.com/p/53afed9941e9)

安装JDK时，写环境变量.bash_profile无权限，用vim 写，推出：wq！强制保存。

[Tomcat安装](https://www.jianshu.com/p/69496fb3495e)

**新安装tomcat后无法启动，主要是：**
详细log:  Error running Tomcat: Error copying configuration files from /Library/apache-tomcat-9.0.0.M13/conf to /Library/Caches/IntelliJIdea2016.2/tomcat/Unnamed_test01/conf: Directory is invalid /Library/apache-tomcat-9.0.0.M13/conf/Catalina

主要是tomcat下Catalina目录没有权限导致，将其设置读写权限即可

**sudo chmod -R 777 apache-tomcat-8.5.29**

