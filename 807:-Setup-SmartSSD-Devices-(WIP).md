# NGD Systems product

## Host enables IP-masquerade

```
$ sudo firewall-cmd --zone=public --query-masquerade
$ sudo firewall-cmd --zone=public --add-masquerade
```

## Setup NFS Volume

```
$ sudo apt install nfs-common nfs-kernel-server
```