#### Site_A-C Configurations ⚙️

**Startup Configuration**
```
Router>en
Router#conf t
Router(config)#int g 8/0
Router(config-if)#ip add 200.100.50.6 255.255.255.252
Router(config-if)#no shut
Router(config-if)#int g 9/0
Router(config-if)#ip add 200.100.50.9 255.255.255.252
Router(config-if)#no shut
Router(config-if)#exit
Router(config)#host Site-C-R

Site-C-R#write
Building configuration...
[OK]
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






