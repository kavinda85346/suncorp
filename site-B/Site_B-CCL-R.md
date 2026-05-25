#### Site_A-C Configurations ⚙️

**Startup Configuration**
```
Switch>en
Switch#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
Switch(config)#host Site-B-MS
Site-B-MS(config)#ip routing
Site-B-MS(config)#int g 1/1/2
Site-B-MS(config-if)#no switchport
Site-B-MS(config-if)#ip add 200.100.50.2 255.255.255.252
Site-B-MS(config-if)#no shut
Site-B-MS(config)#int g 1/1/1
Site-B-MS(config-if)#no switchport
Site-B-MS(config-if)#ip add 200.100.50.5 255.255.255.252
Site-B-MS(config-if)#no shut
Site-B-MS#write
Building configuration...
Compressed configuration from 7383 bytes to 3601 bytes[OK]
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






