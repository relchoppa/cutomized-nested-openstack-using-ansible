# ===== Template konfigurasi /etc/hosts =====

127.0.0.1 localhost

# Controller
172.31.80.182 controller-01
172.31.80.144 controller-02
172.31.80.84 controller-03

# Compute
172.31.80.131 compute-01
172.31.80.87 compute-02
172.31.80.193 compute-03

#VIP
172.31.80.100 vip.internal
172.31.249.100 vip.external

# Control Node
172.31.80.153 control-node

# The following lines are desirable for IPv6 capable hosts
::1 ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
ff02::3 ip6-allhosts

# Notes: Sesuaikan IP dan Hostname dengan Topologi yang anda gunakan
