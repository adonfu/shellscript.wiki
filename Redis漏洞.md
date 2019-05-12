## 漏洞描述
* Redis实例未开启密码认证;
* 如果 Redis 以 root 权限启动且未授权访问，则会造成任意文件写入，最终导致命令执行漏洞。通过命令注入漏洞，黑客可以在服务器上执行任意系统命令，获取服务器权限，造成服务器敏感信息和源代码泄漏;

## 解决方案
* 以低权限⽤户权限启动Redis
* 如非业务需要，绑定Redis在127.0.0.1⽽非0.0.0.0
* 删除 Redis 的 CONFIG、SAVE 等命令
* 开启 AUTH 密码验证(仍然有被利用的风险)

## 解决步骤

修改配置文件redis.conf:
* 将"#bind 127.0.0.1"修改为"bind 127.0.0.1";
* 将"#requirepass foobared"修改为"requirepass yourpasswd"; 
* 将SECURITY这项下面，添加:

    rename-command CONFIG b840fc02d524045429941cc15f59e41cb7be6c52

    rename-command SAVE eliGXix5A2DreBrsQwY6YHkidcDjoYA3DreBssD

* 重启服务:

    pkill redis-server
    
    ./redis-server redis.conf

* useradd -M -s /sbin/nologin redis #以较低权限账号运行Redis服务


Redis漏漏洞洞攻击:https://www.seebug.org/vuldb/ssvid-89715

