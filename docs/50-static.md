






make this file at `/etc/netplan/50-static.yaml`








``` 
network:
  version: 2
  ethernets:
    eno1:
      dhcp4: false
      addresses: [10.0.4.21/24]
      routes:
        - to: default
          via: 10.0.4.1
      nameservers:
        addresses: [10.0.4.1]
```
