# Installation with XCP-NG and XO-Lite

1. Follow [installation steps](https://docs.xcp-ng.org/installation/install-xcp-ng/)
2. Setup ISO Storage

# Create ISO Storage locally

```
# note: tab complete works well for arguments
# as root
mkdir /var/isos
# default permissions are fine
xe sr-create host-uuid=<host UUID> type=file content-type=user name-label="Local File SR" device-config:location=/var/isos
# returns the UUID of the SR
xe sr-scan uuid=<SR UUID>
```

# Share ISO Storage
```
# install samba
yum install samba

# permit samba server through the firewall
iptables -A INPUT -p udp -m udp --dport 137 -j ACCEPT
iptables -A INPUT -p udp -m udp --dport 138 -j ACCEPT
iptables -A INPUT -p tcp -m tcp --dport 139 -j ACCEPT
iptables -A INPUT -p tcp -m tcp --dport 445 -j ACCEPT

# save rules
servicectl restart iptables

vi /etc/samba/smb.conf

# add new section
# NOTE: this is publically writable
[isos]
    comment = ISO Storage
    path = /var/isos
    guest ok = yes
    read only = no
    public = yes
    writeable = yes
    create mask = 0644

systemctl start smb
```

Note: not working as yet, firewall still blocking, but something like this