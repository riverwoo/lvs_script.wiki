部署环境相关：
* CentOS6.5 x64
* Keepalived-1.2.16
* Nginx-1.4.7

<br>主nginx负载均衡：10.0.2.233 （通过keepalived配置了VIP：10.0.2.245供外使用）</br>
<br>副nginx负载均衡：10.0.2.238  （通过keepalived配置了VIP：10.0.2.245供外使用）</br>

后端web服务器：
<br>10.0.2.234</br>
<br>10.0.2.235</br>
<br>注：省略nginx安装步骤。</br>

1、	主、副服务器nginx配置：
vi /usr/local/nginx/conf/nginx.conf
```
....
upstream www.test.com {
    server 10.0.2.234:80;
    server 10.0.2.235:80;
}


    server {
        listen       80;
        #server_name  localhost;

        #charset koi8-r;

        #access_log  logs/host.access.log  main;


        location / {
           proxy_next_upstream error timeout http_500 http_502 http_504;
           proxy_pass http://www.test.com;
           proxy_set_header Host $Host;
           proxy_set_header X-Real-IP $remote_addr;
}
....
```

2、	安装keepalived
<br>yum -y install popt popt-devel</br>

<br>cd /data/software</br>
<br>wget http://www.keepalived.org/software/keepalived-1.2.16.tar.gz</br>
<br>tar zxf ../software/keepalived-1.2.16.tar.gz</br>
<br>cd keepalived-1.2.8</br>
<br>./configure --prefix=/usr/local/keepalived --sysconf=/etc</br>
<br>make && make install</br>

<br>cp /usr/local/keepalived/sbin/keepalived  /bin/</br>
<br>chkconfig --add keepalived</br>
<br>chkconfig keepalived on</br>

3、	keepalive设置
<br>cp /etc/keepalived/keepalived.conf /etc/keepalived/keepalived.conf_bak</br>

MASTER：
<br>vi /etc/keepalived/keepalived.conf</br>

```
! Configuration File for keepalived

global_defs {
   notification_email {
     admin@test.com
   }
   notification_email_from admin@test.com
   smtp_server smtp.test.com
   smtp_connect_timeout 30
   router_id LVS_DEVEL
}

vrrp_script Monitor_nginx {
    script "/home/monitor_nginx.sh"
    interval 2
    weight 2
}

vrrp_instance VI_1 {
    state MASTER   #(主机为MASTER，备用机为BACKUP)
    interface eth0 #(HA监测网络接口)
    virtual_router_id 51  #(主、备机的virtual_router_id必须相同)
    priority 100  #(优先级[1-254之间]，备节点必须比主节点低,值越大优先级越高)
    advert_int 1 #(组播信息发送间隔，两个节点设置必须一样)
    authentication { #(设置验证信息，两个节点必须一致)
        auth_type PASS #(VRRP认证方式)
        auth_pass 1234 #(密码)
    }


    track_script {
        Monitor_nginx #(调用nginx进程检测脚本)
    }

    virtual_ipaddress { #(指定虚拟IP, 两个节点设置必须一样)
        10.0.2.245
    }
}
```
默认的配置文件中，没有子网掩码，从而导致使用了默认子网掩码255.255.255.255，如果导致无法从其它机器访问虚拟IP（keepalived虚拟IP无法ping通），可将虚拟IP加上子网掩码(10.0.2.245/24)

按同样的方法配置BACKUP节点并修改配置文件，可将MASTER节点的配置文件复制到BACKUP节点，并修改以下几项：
<br>state BACKUP</br>
<br>priority 80 #(priority比MASTER稍低即可)</br>

<br>4、	监控nginx进程的脚本：monitor_nginx.sh 内容如下：</br>
vi /home/monitor_nginx.sh
```
#!/bin/bash
if [ "$(ps -ef | grep "nginx: master process"| grep -v grep )" == "" ]
 then
 killall keepalived
fi
```
chmod +x /home/monitor_nginx.sh

<br>10.0.2.233 10.0.2.238都启动keepalived：</br>
<br>service keepalived start</br>

<br>当keepalived启动后，我们可以用命令：</br>
<br>ip add show eth0 来看我们的eth0网卡是否被添加了虚拟IP，如下图：</br>
![](http://diantou.tk/wp-content/uploads/2016/07/keepalived1.jpg)

到此安装完成，测试MASTER节点down掉，虚拟IP自动绑定到BACKUP节点上。
![](http://diantou.tk/wp-content/uploads/2016/07/keepalived2.jpg)
访问虚拟IP或域名会访问到后端web地址，本例中10.0.2.234为内部应用子站服务器，10.0.2.235为内部IPCC服务器，访问虚拟IP均能访问到234及235地址。
![](http://diantou.tk/wp-content/uploads/2016/07/keepalived3.jpg)