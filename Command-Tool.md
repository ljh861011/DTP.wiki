# 启动
    java -jar dtp-command-line-0.0.1.jar 
    注意：jdk版本要求1.8及以上
 
# **命令**
## 1.connect 
     -t 数据库类型：可选值：oracle,sqlserver,db2,mysql
     --url jdbc格式url
     -u <user> 
     -p <password> 
     示例：connect --url jdbc:mysql://localhost:3306/test-way  -u charm -p 123456 -t mysql
## 2.config
    -a  将所有表导出配置===目前无效
    -t <tableName> <tableName> .... 将指定的表导出配置
    -d  配置导出到的目录，默认导出到当前目录
    -m  消息类型
    示例：config -t tbl_lanewaste -m 003 -t tbl_task -m 500 -d /Users/lijinhui/Documents/m_code/think/java/dtp-command-line/ini
## 3.exit
     退出