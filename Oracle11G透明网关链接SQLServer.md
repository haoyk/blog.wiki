环境说明


透明网关跟Oracle服务在同一服务器上

Oracle客户端连接工具PLSQL Developer (64位)

操作步骤
正常安装Orgcle11g，我的安装目录C:\oracle\product\11.2.0\dbhome_1
安装透明网关win64_11gR2_gateways image.png 由于我Oracle跟透明网关在一台服务器，所以这里网关的路径必须在Oracle的home下。 安装一路下一步默认配置即可，端口号不必修改。
安装完之后，修改C:\oracle\product\11.2.0\dbhome_1\dg4msql\admin\dg4msql.ora文件 重命名为niananhebei.ora，niananhebei是SID后面会用到，文件内容：
HS_FDS_CONNECT_INFO=192.168.1.84//bxshop  
HS_FDS_TRACE_LEVEL=OFF  
HS_FDS_RECOVERY_ACCOUNT=RECOVER  
HS_FDS_RECOVERY_PWD=RECOVER  
HS_FDS_CONNECT_INFO设置为SqlServer的连接信息，格式为IP/实例名/数据库名。

修改C:\oracle\product\11.2.0\dbhome_1\NETWORK\ADMIN\tnsnames.ora文件，底部添加如下节点
niananhebei =  
  (DESCRIPTION =
    (ADDRESS_LIST =
      (ADDRESS = (PROTOCOL = TCP)(HOST = localhost)(PORT = 1521))
    )
    (CONNECT_DATA=(SID=niananhebei))
    (HS=OK)
  )
注意niananhebei是上一步的SID。

修改C:\oracle\product\11.2.0\dbhome_1\NETWORK\ADMIN\listener.ora文件，在SID_LIST下添加
    (SID_DESC =
      (SID_NAME = niananhebei)
      (ORACLE_HOME = c:\oracle\product\11.2.0\dbhome_1)
      (PROGRAM = dg4msql)
    )
效果如图： image.png 注意SID_NAME 为上一步的SID值，PROGRAM固定写dg4msql

重启监听程序 打开CMD运行
lsnrctl stop  
lsnrctl start  
至此服务器端配置完成，下面来创建database link。 打开PLSQL客户端，以system Normal身份登录Oracle 执行sql脚本：

create database link niananhebei  
connect to sa identified by "123456"  
using 'niananhebei';  
第一行 niananhebei是database link名称， 第二行是SqlServer用户名密码， 第三行using 'niananhebei'，是tnsnames节点名称。

最后运行查询脚本测试是否成功：

select * from 表名@niananhebei  
[END]