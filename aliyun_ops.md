# 阿里云安装OpenSIPS

## 添加 Universe 源

```shell
sudo add-apt-repository universe
sudo apt update
```

## Keepalived 安装

### Master 主机配置

```shell
sudo apt install keepalived -y

cat > /etc/keepalived/keepalived.conf << 'EOF'
! Configuration File for keepalived
global_defs {
  script_user root
  router_id opensips_master
}

vrrp_script chk_opensips {
    script "/home/build/check_opensips.sh"
    interval 2
    weight 3
}

vrrp_instance VI_1 {
    state MASTER
    interface eth0
    unicast_src_ip 192.168.50.201
    unicast_peer {
      192.168.50.202
    }
    virtual_router_id 50
    virtual_ipaddress {
      192.168.50.200
    }
    priority 151
    advert_int 1
    authentication {
      auth_type PASS
      auth_pass 123456!@#
    }
    track_script {
        chk_opensips
    }
}
EOF

cd /home/build
chmod +x check_opensips.sh
```

### Backup 备机配置

```shell
sudo apt install keepalived -y

cat > /etc/keepalived/keepalived.conf << 'EOF'
! Configuration File for keepalived
global_defs {
    script_user root
    router_id opensips_backup
}

vrrp_instance VI_1 {
    state BACKUP
    interface eth0
    unicast_src_ip 192.168.50.202
    unicast_peer {
        192.168.50.201
    }
    virtual_router_id 50
    virtual_ipaddress {
        192.168.50.200
    }
    priority 150
    advert_int 1
    authentication {
        auth_type PASS
        auth_pass 123456!@#
    }
    notify_master /home/build/notify_master.sh
    notify_backup /home/build/notify_backup.sh
}
EOF

cd /home/build
chmod +x notify_*
```

### 启动与确认

```shell
systemctl start keepalived
systemctl status keepalived
ip a | grep inet
```

Master 网口有 `192.168.50.200` VIP 即为成功。

## OpenSIPS 安装

### 依赖安装

```shell
apt install -y autoconf automake libtool bison flex build-essential libncurses-dev libssl-dev mysql-client libmysqlclient-dev libpcre3 libpcre3-dev libmicrohttpd-dev
apt install -y librabbitmq-dev
apt install -y libhiredis-dev
```

### 编译安装

```shell
wget https://opensips.org/pub/opensips/2.4.9/opensips-2.4.9.tar.gz
tar -zxvf opensips-2.4.9.tar.gz
cd opensips-2.4.9
make all
make menuconfig
```

menuconfig 中按需选择模块：

```text
cachedb_redis
db_mysql
dialplan
event_rabbitmq
httpd
proto_tls
proto_wss
tls_mgm
```

### 配置与启动

```shell
/usr/local/etc/opensips/opensips.cfg

# 修改启动参数
opensipsctlrc:STARTOPTIONS="-m4096 -M64"

opensipsctl start
ps -ef | grep opensips
opensips -DEddd
```

## 日志文件

```shell
mkdir -p /var/log/opensips/
echo "local0.* /var/log/opensips/opensips.log" > /etc/rsyslog.d/opensips.conf
service rsyslog restart
opensipsctl restart
```

logrotate：

```shell
cat > /etc/logrotate.d/opensips <<EOF
/var/log/opensips/*log {
  su root root
  daily
  missingok
  rotate 7
  dateext
  compress
  delaycompress
  notifempty
  sharedscripts
  postrotate
    if [ -f /var/run/opensips.pid ]; then
      kill -USR1 \`cat /var/run/opensips.pid\`
    fi
  endscript
}
EOF

logrotate -d /etc/logrotate.d/opensips
logrotate -f /etc/logrotate.d/opensips
```

rsyslog 动态日志示例：

```text
template(name="opensips_daily" type="string"
         string="/var/log/opensips/%$YEAR%%$MONTH%%$DAY%.log")

local0.* action(type="omfile" dynaFile="opensips_daily")
```

