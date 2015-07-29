The GrcBoxServer is divided in several projects in different directories. The code is distributed as following:

*. Libs (lib): This project contains the required libraries to compile and run the GRCBoxServer. Having all of them in the same project simplifies project management.

*. NMDBusIface: This project contains a set of Java classes that allow to interact with the NetworkManager's DBus interface. It has been created using introspection and the CreateInterface program included in the package dbus-java-bin.

*. GrcBoxCommon: This project contains the common client/server java classes. This classes define the resources and the common types.

*. GrcBoxServer: This project contains the code of the GrcBoxServer. All the functionalities are implemented in this project.

The rest of this section explains how the GrcBoxServer works. The idea is to help those developers who want to collaborate.

# Server Classes

The GrcBox server is divided in several packages and classes that interact to provide the desired functionality.

The JAVADoc of the project can be found [[http://grcdev.github.io/GrcBox/doc/ |at our github site]]. In this section we describe only the most inportant classes.

### GrcBoxServerApplication
This class configures and instantiates the REST server. It also configure and starts the RulesDB class and the NetworkInterfaceManager class.

### Resources 
Each request is routed to a specific resource. Resources call the corresponding methods of the RulesDB class. The classes that includes the different resources are:
```
AppServerResource.java
AppsServerResource.java
IfaceServerResource.java
IfacesServerResource.java
RootServerResource.java
RuleServerResource.java
RulesServerResource.java
```
And the routes are defined at the `GrcBoxServerApplication` class:

```
router.attach("/", RootServerResource.class);
router.attach("/apps", AppsServerResource.class);
router.attach("/ifaces", IfacesServerResource.class);
router.attach("/ifaces/{ifaceId}", IfaceServerResource.class);
router.attach("/apps/{appId}", authenticated(AppServerResource.class));
router.attach("/apps/{appId}/rules", authenticated(RulesServerResource.class));
router.attach("/apps/{appId}/rules/{ruleId}", authenticated(RuleServerResource.class));
```

### RulesDB
This is the most important class of the GrcBoxServer. It keeps a database of the applications and rules registered in the server. It also instatiates a NetworkInterfaceManager to monitor the status of the network interfaces. When a new rule is added or a rule has to be removed, it calls the class IpTablesManager. Routing rules are created using shell commands.

### IpTablesManager
The IpTablesManager class start the "iptables-restore" command when the server is started, new rules are written through a file pipe to the "iptables-restore" stdio stream.

### NetworkInterfaceManager
This class monitors the status of the network interfaces and notifies the RulesDB class every time an event occurs. It also supports Access Point management [only in branch aplisting]. To monitor the status of the interfaces it uses the NetworkManager's DBus interface through the classes contained in the project NMDbusIface.

### Port-based Routing Policy and IP routing configuration 
To implement the port-based routing we have followed this manual http://www.linuxhorizon.ro/iproute2.html. Everything is implemented in the RulesDB class. The purpose of this example is to illustrate the use of the Port-based Routing on linux manually.

### Manual Example 
Assume that GrcBox has 2 wireless interfaces connected to internet. The first one (wlan1) is connected to a High Speed but inestable AP, the second one (wlan2) is conected to a Low Speed but very stable AP. While wlan0 is the inner interface where the client is connected. By default, using network manager, we have configured GrcBox to use wlan2, however, we want to use wlan1 for web browsing.
```
wlan0 ip: 192.168.44.1
wlan1 ip: 192.168.5.148
wlan2 ip: 192.168.43.27
```
### Preconfiguration
Before configuring anything, the routing tables will look like this:
```
  # ip route
  default via 192.168.43.1 dev wlan2  proto static 
  192.168.5.0/24 dev wlan1  proto kernel  scope link  src 192.168.5.148  metric 9 
  192.168.43.0/24 dev wlan2  proto kernel  scope link  src 192.168.43.27  metric 9 
  192.168.44.0/24 dev wlan0  proto kernel  scope link  src 192.168.44.1 
```

We need to activate nat with
```
  # iptables -t nat -A POSTROUTING -o wlan1 -j MASQUERADE
  # iptables -t nat -A POSTROUTING -o wlan2 -j MASQUERADE
```

iptables rules look like this:

```
  # iptables -v -t nat -L
  Chain PREROUTING (policy ACCEPT 0 packets, 0 bytes)
  pkts bytes target     prot opt in     out     source               destination         
  Chain INPUT (policy ACCEPT 0 packets, 0 bytes)
  pkts bytes target     prot opt in     out     source               destination         
  Chain OUTPUT (policy ACCEPT 1 packets, 76 bytes)
  pkts bytes target     prot opt in     out     source               destination         
  Chain POSTROUTING (policy ACCEPT 0 packets, 0 bytes)
  pkts bytes target     prot opt in     out     source               destination         
    0     0 MASQUERADE  all  --  any    wlan1   anywhere             anywhere            
    1    76 MASQUERADE  all  --  any    wlan2   anywhere             anywhere
```    
We also need to enable Ip forwarding 

`# echo  1 > /proc/sys/net/ipv4/ip_forward`
 
and disable   the reverse path filtering by

  `# for f in /proc/sys/net/ipv4/conf/*/rp_filter; do echo 0 > $f; done`
  
### Marking Packets 
To mark packets we use the table mangle of iptables and the target -j MARK. This rule will mark all the incomming packets from wlan0 and dport 80 with label 1.

  `# iptables -t mangle -A PREROUTING -i wlan0 -p tcp --dport 80 -j MARK --set-mark 1`
  
### Routing Marked packet using a special Routing table
THe next step is to define a routing table for marked packet:

`  # ip rule add fwmark 1 table 1`
  
### Add Routes to Routing Table
Finally we need to add a default routing entry in table 1

`  # ip route add table 1 default dev wlan1 via 192.168.5.1`
  
The server needs to monitor the source IP and the gateway of outgoing interfaces to update the default rule.