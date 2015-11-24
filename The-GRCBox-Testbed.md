##  ***This project is in a draft status.***

To simulate mobility and contacts between GRCBox nodes the "GRCBox Testbed" will use **tc** to simulate down-link and up-link events in our network.

Some notes:
```title="Adding a 100% losses for an specific IP address"
tc qdisc del dev <iface> root
tc qdisc add dev <iface> root handle 1: prio
tc qdisc add dev <iface> parent 1:1 handle 2: netem loss <losses>%
tc filter add dev <iface> parent 1:0 protocol ip pref <pref> handle ::55 u32 match ip dst 1.2.3.4 flowid 2:1
tc filter add dev <iface> parent 1:0 protocol ip pref <pref2> handle ::55 u32 match ip dst 1.2.3.5 flowid 2:1
```

``` title="Removing the previous filters"
tc filter delete dev <iface> parent 1: prio <pref> protocol ip u32
tc filter delete dev <iface> parent 1: prio <pref2> protocol ip u32
```

