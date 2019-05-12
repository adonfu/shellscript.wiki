## 漏洞描述
* MySQL存在弱口令: root@::1:root, root@127.0.0.1:root
* MySQL采用弱口令容易被⿊客猜解从而获取据权限，导致据被黑客偷窃、删除等;同时，⿊客可能再基于数据库进一步获取系统权限。

## 解决⽅方案
改用更复杂的密码，推荐字母、数字、特殊符号组合，长度高于10位;

## 解决步骤
 
mysql -u root -p

mysql> SET PASSWORD FOR 'root'@'localhost' = PASSWORD('yourspasswd');

mysql> SET PASSWORD FOR 'root'@'::1' = PASSWORD('yourspasswd');

mysql> SET PASSWORD FOR 'root'@'127.0.0.1'=PASSWORD('yourspasswd');
