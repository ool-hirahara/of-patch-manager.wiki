##Network Configuration

以下はOVSのみを使う例（仮）。  
ブリッジとして機器を接続して、そこにポートを足していく。  
本来はmininetでの構築手順を記載する予定。  

###Open vSwitch  

Add bridge

    sudo ovs-vsctl add-br spine1  
    sudo ovs-vsctl add-br leaf1  
    sudo ovs-vsctl add-br leaf2  
    sudo ovs-vsctl add-br host1  
    sudo ovs-vsctl add-br host2  
    sudo ovs-vsctl add-br host3  
    sudo ovs-vsctl add-br host4  

Set controller  

    sudo ovs-vsctl set-controller spine1 tcp:192.168.56.101:6633  
    sudo ovs-vsctl set-controller leaf1 tcp:192.168.56.101:6633  
    sudo ovs-vsctl set-controller leaf2 tcp:192.168.56.101:6633  
    sudo ovs-vsctl set-controller host1 tcp:192.168.56.101:6633  
    sudo ovs-vsctl set-controller host2 tcp:192.168.56.101:6633  
    sudo ovs-vsctl set-controller host3 tcp:192.168.56.101:6633  
    sudo ovs-vsctl set-controller host4 tcp:192.168.56.101:6633  
  

Add port  

    sudo ovs-vsctl add-port spine1 leaf1gw-veth
    sudo ovs-vsctl add-port spine1 leaf2gw-veth
    sudo ovs-vsctl add-port leaf1 host1gw-veth
    sudo ovs-vsctl add-port leaf1 host2gw-veth
    sudo ovs-vsctl add-port leaf1 leaf1-veth
    sudo ovs-vsctl add-port leaf2 host3gw-veth
    sudo ovs-vsctl add-port leaf2 host4gw-veth
    sudo ovs-vsctl add-port leaf2 leaf2-veth
    sudo ovs-vsctl add-port host1 host1-veth
    sudo ovs-vsctl add-port host2 host2-veth
    sudo ovs-vsctl add-port host3 host3-veth
    sudo ovs-vsctl add-port host4 host4-veth

Modify datapath_id  
※ここで指定するdpidは後述のデバイス登録の際の「datapathId」と一致させること。

    sudo ovs-vsctl set bridge spine1 other-config:datapath-id=1000caa84d45e94a
    sudo ovs-vsctl set bridge leaf1 other-config:datapath-id=10004e689bc16045
    sudo ovs-vsctl set bridge leaf2 other-config:datapath-id=1000ba53c2cace4c

##Database settings  

Register devices

    curl -X POST -H "Content-Type:application/json" -d "{'deviceName':'leaf1','deviceType':'Leaf','datapathId':'10004e689bc16045','ofcIp':'192.168.56.101:28080'}" "http://192.168.56.101:18080/ofpm/device_mng/"
    curl -X POST -H "Content-Type:application/json" -d "{'deviceName':'leaf2','deviceType':'Leaf','datapathId':'1000ba53c2cace4c','ofcIp':'192.168.56.101:28080'}" "http://192.168.56.101:18080/ofpm/device_mng/"
    curl -X POST -H "Content-Type:application/json" -d "{'deviceName':'spine1','deviceType':'Spine','datapathId':'1000caa84d45e94a','ofcIp':'192.168.56.101:28080'}" "http://192.168.56.101:18080/ofpm/device_mng/"
    curl -X POST -H "Content-Type:application/json" -d "{'deviceName':'switch1','deviceType':'Switch','datapathId':'10009689b93ac149','ofcIp':'192.168.56.101:28080'}" "http://192.168.56.101:18080/ofpm/device_mng/"

    curl -X POST -H "Content-Type:application/json" -d "{'deviceName':'host1','deviceType':'Server','datapathId':'','ofcIp':''}" "http://192.168.56.101:18080/ofpm/device_mng/"
    curl -X POST -H "Content-Type:application/json" -d "{'deviceName':'host2','deviceType':'Server','datapathId':'','ofcIp':''}" "http://192.168.56.101:18080/ofpm/device_mng/"
    curl -X POST -H "Content-Type:application/json" -d "{'deviceName':'host3','deviceType':'Server','datapathId':'','ofcIp':''}" "http://192.168.56.101:18080/ofpm/device_mng/"
    curl -X POST -H "Content-Type:application/json" -d "{'deviceName':'host4','deviceType':'Server','datapathId':'','ofcIp':''}" "http://192.168.56.101:18080/ofpm/device_mng/"


Register port info  

    curl -X POST -H "Content-Type:application/json" -d "{'portName':'leaf1gw-veth','portNumber':101,'band':'10Gbps'}" "http://192.168.56.101:18080/ofpm/device_mng/port/spine1"
    curl -X POST -H "Content-Type:application/json" -d "{'portName':'leaf2gw-veth','portNumber':102,'band':'10Gbps'}" "http://192.168.56.101:18080/ofpm/device_mng/port/spine1"

    curl -X POST -H "Content-Type:application/json" -d "{'portName':'host1gw-veth','portNumber':101,'band':'1Gbps'}" "http://192.168.56.101:18080/ofpm/device_mng/port/leaf1"
    curl -X POST -H "Content-Type:application/json" -d "{'portName':'host2gw-veth','portNumber':102,'band':'1Gbps'}" "http://192.168.56.101:18080/ofpm/device_mng/port/leaf1"
    curl -X POST -H "Content-Type:application/json" -d "{'portName':'leaf1-veth','portNumber':103,'band':'10Gbps'}" "http://192.168.56.101:18080/ofpm/device_mng/port/leaf1"

    curl -X POST -H "Content-Type:application/json" -d "{'portName':'host3gw-veth','portNumber':101,'band':'1Gbps'}" "http://192.168.56.101:18080/ofpm/device_mng/port/leaf2"
    curl -X POST -H "Content-Type:application/json" -d "{'portName':'host4gw-veth','portNumber':102,'band':'1Gbps'}" "http://192.168.56.101:18080/ofpm/device_mng/port/leaf2"
    curl -X POST -H "Content-Type:application/json" -d "{'portName':'leaf2-veth','portNumber':103,'band':'10Gbps'}" "http://192.168.56.101:18080/ofpm/device_mng/port/leaf2"

    curl -X POST -H "Content-Type:application/json" -d "{'portName':'host1-veth','portNumber':1,'band':'1Gbps'}" "http://192.168.56.101:18080/ofpm/device_mng/port/host1"

    curl -X POST -H "Content-Type:application/json" -d "{'portName':'host2-veth','portNumber':1,'band':'1Gbps'}" "http://192.168.56.101:18080/ofpm/device_mng/port/host2"

    curl -X POST -H "Content-Type:application/json" -d "{'portName':'host3-veth','portNumber':1,'band':'1Gbps'}" "http://192.168.56.101:18080/ofpm/device_mng/port/host3"

    curl -X POST -H "Content-Type:application/json" -d "{'portName':'host4-veth','portNumber':1,'band':'1Gbps'}" "http://192.168.56.101:18080/ofpm/device_mng/port/host4"


Register connecting device information  

    curl -X POST -H "Content-Type:application/json" -d "{'links':[{'band':'10240','link':[{'deviceName':'leaf1','portName':'leaf1-veth'},{'deviceName':'spine1','portName':'leaf1gw-veth'}]}]}" "http://192.168.56.101:18080/ofpm/physical_topology/connect"
    curl -X POST -H "Content-Type:application/json" -d "{'links':[{'band':'10240','link':[{'deviceName':'leaf2','portName':'leaf2-veth'},{'deviceName':'spine1','portName':'leaf2gw-veth'}]}]}" "http://192.168.56.101:18080/ofpm/physical_topology/connect"
    curl -X POST -H "Content-Type:application/json" -d "{'links':[{'band':'1024','link':[{'deviceName':'host1','portName':'host1-veth'},{'deviceName':'leaf1','portName':'host1gw-veth'}]}]}" "http://192.168.56.101:18080/ofpm/physical_topology/connect"
    curl -X POST -H "Content-Type:application/json" -d "{'links':[{'band':'1024','link':[{'deviceName':'host2','portName':'host2-veth'},{'deviceName':'leaf1','portName':'host2gw-veth'}]}]}" "http://192.168.56.101:18080/ofpm/physical_topology/connect"
    curl -X POST -H "Content-Type:application/json" -d "{'links':[{'band':'1024','link':[{'deviceName':'host3','portName':'host3-veth'},{'deviceName':'leaf2','portName':'host3gw-veth'}]}]}" "http://192.168.56.101:18080/ofpm/physical_topology/connect"
    curl -X POST -H "Content-Type:application/json" -d "{'links':[{'band':'1024','link':[{'deviceName':'host4','portName':'host4-veth'},{'deviceName':'leaf2','portName':'host4gw-veth'}]}]}" "http://192.168.56.101:18080/ofpm/physical_topology/connect"
