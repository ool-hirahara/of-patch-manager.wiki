
![OF-Pache_tutorial_NW構成](https://lh5.googleusercontent.com/SEZA95I51_ALu1ZrUOyx50VCw4V1YzS3ygrGW3aiZ_j3aVJI89fAoImZ4Gy-iEaezn_DtUQJT-ym_ZY=w1315-h836-rw)

★この図の通りの構成を作ります。
　という説明を書く。

この図はOF-Patchを用いた構成例を示しています。


This figure shows OF-Patch configuration example.
We make the same configuration as this figure.

##Network Configuration

##Install mininet  

We need mininet to make same device configure.  

    git clone git://github.com/mininet/mininet  
    sudo mininet/util/install.sh -a

##Run mininet

    sudo python /tmp/of-patch-openflow-controller/ofp_ofc_ryu/tools/mininet_3sw4host_topo.py  

##Database settings  

★図の中のホスト、スイッチのようなデバイスを登録する。
　と書く。

We will register the devices information as a previous figure.
[[Device_mng]]  

####Register Device  
    curl -X POST -H "Content-Type:application/json" -d "{'deviceName':'spine1','deviceType':'Spine','datapathId':'0000001432086945','ofcIp':'<your_ip_address>:28080'}" "http://<your_ip_address>:18080/ofpm/device_mng/"  
    curl -X POST -H "Content-Type:application/json" -d "{'deviceName':'leaf1','deviceType':'Leaf','datapathId':'0000d6611643814c','ofcIp':'<your_ip_address>:28080'}" "http://<your_ip_address>:18080/ofpm/device_mng/"  
    curl -X POST -H "Content-Type:application/json" -d "{'deviceName':'leaf2','deviceType':'Leaf','datapathId':'0000463203ebe642','ofcIp':'<your_ip_address>:28080'}" "http://<your_ip_address>:18080/ofpm/device_mng/"  
    curl -X POST -H "Content-Type:application/json" -d "{'deviceName':'host1','deviceType':'Server','datapathId':'','ofcIp':''}" "http://<your_ip_address>:18080/ofpm/device_mng/"  
    curl -X POST -H "Content-Type:application/json" -d "{'deviceName':'host2','deviceType':'Server','datapathId':'','ofcIp':''}" "http://<your_ip_address>:18080/ofpm/device_mng/"  
    curl -X POST -H "Content-Type:application/json" -d "{'deviceName':'host3','deviceType':'Server','datapathId':'','ofcIp':''}" "http://<your_ip_address>:18080/ofpm/device_mng/"  
    curl -X POST -H "Content-Type:application/json" -d "{'deviceName':'host4','deviceType':'Server','datapathId':'','ofcIp':''}" "http://<your_ip_address>:18080/ofpm/device_mng/"  

★各デバイスが持ってるポート情報を登録する。
　と書く。

We will register the port of each devices.  
[[Port]]  


####Register Port  
    curl -X POST -H "Content-Type:application/json" -d "{'portName':'spine1-eth1','portNumber':1,'band':'10Gbps'}" "http://<your_ip_address>:18080/ofpm/device_mng/port/spine1"  
    curl -X POST -H "Content-Type:application/json" -d "{'portName':'spine1-eth2','portNumber':2,'band':'10Gbps'}" "http://<>:18080/ofpm/device_mng/port/spine1"  
    
    curl -X POST -H "Content-Type:application/json" -d "{'portName':'leaf1-eth1','portNumber':1,'band':'10Gbps'}" "http://<your_ip_address>:18080/ofpm/device_mng/port/leaf1"  
    curl -X POST -H "Content-Type:application/json" -d "{'portName':'leaf1-eth2','portNumber':2,'band':'1Gbps'}" "http://<your_ip_address>:18080/ofpm/device_mng/port/leaf1"  
    curl -X POST -H "Content-Type:application/json" -d "{'portName':'leaf1-eth3','portNumber':3,'band':'1Gbps'}" "http://<your_ip_address>:18080/ofpm/device_mng/port/leaf1"  
    curl -X POST -H "Content-Type:application/json" -d "{'portName':'leaf2-eth1','portNumber':1,'band':'10Gbps'}" "http://<your_ip_address>:18080/ofpm/device_mng/port/leaf2"  
    curl -X POST -H "Content-Type:application/json" -d "{'portName':'leaf2-eth2','portNumber':2,'band':'1Gbps'}" "http://<your_ip_address>:18080/ofpm/device_mng/port/leaf2"  
    curl -X POST -H "Content-Type:application/json" -d "{'portName':'leaf2-eth3','portNumber':3,'band':'1Gbps'}" "http://<your_ip_address>:18080/ofpm/device_mng/port/leaf2"  
    
    curl -X POST -H "Content-Type:application/json" -d "{'portName':'host1-eth0','portNumber':1,'band':'1Gbps'}" "http://<your_ip_address>:18080/ofpm/device_mng/port/host1"  
    curl -X POST -H "Content-Type:application/json" -d "{'portName':'host2-eth0','portNumber':1,'band':'1Gbps'}" "http://<your_ip_address>:18080/ofpm/device_mng/port/host2"  
    curl -X POST -H "Content-Type:application/json" -d "{'portName':'host3-eth0','portNumber':1,'band':'1Gbps'}" "http://<your_ip_address>:18080/ofpm/device_mng/port/host3"  
    curl -X POST -H "Content-Type:application/json" -d "{'portName':'host4-eth0','portNumber':1,'band':'1Gbps'}" "http://<your_ip_address>:18080/ofpm/device_mng/port/host4"  


★先ほど登録したポートとポートをつなぐための経路を入れる。
　と書く。

Connecting to port
[[Connect]]  

####Register Connection Information  
    curl -X POST -H "Content-Type:application/json" -d "{'links':[{'band':'10240','link':[{'deviceName':'leaf1','portName':'leaf1-eth1'},{'deviceName':'spine1','portName':'spine1-eth1'}]}]}" "http://<your_ip_address>:18080/ofpm/physical_topology/connect"  
    curl -X POST -H "Content-Type:application/json" -d "{'links':[{'band':'10240','link':[{'deviceName':'leaf2','portName':'leaf2-eth1'},{'deviceName':'spine1','portName':'spine1-eth2'}]}]}" "http://<your_ip_address>:18080/ofpm/physical_topology/connect"  
    curl -X POST -H "Content-Type:application/json" -d "{'links':[{'band':'1024','link':[{'deviceName':'host1','portName':'host1-eth0'},{'deviceName':'leaf1','portName':'leaf1-eth2'}]}]}" "http://<your_ip_address>:18080/ofpm/physical_topology/connect"  
    curl -X POST -H "Content-Type:application/json" -d "{'links':[{'band':'1024','link':[{'deviceName':'host2','portName':'host2-eth0'},{'deviceName':'leaf1','portName':'leaf1-eth3'}]}]}" "http://<your_ip_address>:18080/ofpm/physical_topology/connect"  
    curl -X POST -H "Content-Type:application/json" -d "{'links':[{'band':'1024','link':[{'deviceName':'host3','portName':'host3-eth0'},{'deviceName':'leaf2','portName':'leaf2-eth2'}]}]}" "http://<your_ip_address>:18080/ofpm/physical_topology/connect"  
    curl -X POST -H "Content-Type:application/json" -d "{'links':[{'band':'1024','link':[{'deviceName':'host4','portName':'host4-eth0'},{'deviceName':'leaf2','portName':'leaf2-eth3'}]}]}" "http://<your_ip_address>:18080/ofpm/physical_topology/connect"  

★これで下準備は完了です。とかく


##Verification

![GUI_初期状態](https://lh5.googleusercontent.com/flKO3UnHYa5ToyhYjlIfshD3wuUfPxi3usmRGjsdNSUDpbuBQt_tO22cBUixDjPduOKyEFY_280U1h0=w1315-h836-rw)

★GUIを載せる  
　さっき登録した機器情報に基づいて描画されている。  
　と説明する。    

★mininetのほうの構成も紹介する  
　mininetも起動しておく。  
　今はこことここがトポロジ的にはつながってるけど  
　pingをうつと通らない。  
　かつ、dump-flowしても何も入ってない。と説明。  

![GUI_接続前](https://lh3.googleusercontent.com/bLXeCkucSQ4KvyyeG1moDbK_0Sf2OqhndDyADR5bdeSzskARFrOvonSuE37dUp3yq42hd5CcFAmnzHA=w1315-h836-rw)

★GUIから線をつないだ画像を見せる。  
　ホストのポート同士をクリックしてつなぐ。  
　ウインドウが出るのでOKとする。  
　画面左上のcommitを押す。  
　その後successがでれば成功。  

![GUI_接続後](https://lh4.googleusercontent.com/kUi2uKHiZ-mQYdk09ZVHqC2iG346kak6yN35WZEiyVq8vOB572xLLbLZvVBFDovRuF-siKULt8gSRcQ=w1315-h836-rw)

★ここでpingを打つととおるよね。と書く。  
　フローを見ても入ってるよね。と書く。  
  
★GUIから再度線を切り、  
　フローがなくなったところを見せる。  
　pingが不通となったところも紹介する。  

![GUI_切断前](https://lh4.googleusercontent.com/O5BDF-BCE7DPfaNjOUDkzVNT7n7TIZQw_tqjz0GiJPzWoIHnukva3Wr4U4t8Uuwu88ILh1lrO8P46Pg=w1315-h836-rw)
