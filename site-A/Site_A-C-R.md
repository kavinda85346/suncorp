#### Site_A-C Configurations ⚙️

**Startup Configuration**
```
Router>en
Router#conf t
Router(config)#host Site-A-R
Site-A-R(config)#int g 9/0
Site-A-R(config-if)#ip add 200.100.50.1 255.255.255.252
Site-A-R(config-if)#no shut
Site-A-R(config)#int g 8/0
Site-A-R(config-if)#ip add 200.100.50.10 255.255.255.252
Site-A-R(config-if)#no shut
Site-A-R(config)#int g 0/0
Site-A-R(config-if)#no shut
```

**Vlan Configuration**
```
```

**VLAN Interface Configuration**
```
```

**Trunk Configuration**
```
```

**Switchports VLAN Assignment**
```
```

**Port Channel Configuration**
```
```

**STP Configuration**
```
```






