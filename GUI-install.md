「★」で始まる行は記載方針を検討中です。

* * *

##Install OF-Patch GUI

★媒体がgithubにないのでアップロードするべき？  
　以下はドライブのほうに上がってたtar.gzを使う場合の手順  

    sudo tar zxvf ofp-gui.tar.gz -C /var/www/html  

####Modify config file

`sudo vi /var/www/html/ofc/ryu/ctrl/ofp/common/Definition.js`  

Edit as follows:  

    var OFPM_URL = "http://<your Ip address>:18080/ofpm";  
    var OFPM_PARAM_DATA_DEVICENAME = "<your device name>"  

★ここの「OFPM_PARAM_DATA_DEVICENAME」に機器情報を登録しておかないとGUIに表示されない。  
　たとえばspine1,leaf1,leaf2,host1,host2,host3,host4 を登録する場合は

    var OFPM_PARAM_DATA_DEVICENAME = "spine1,leaf1,leaf2,host1,host2,host3,host4"  

  とする必要がある。
　これはOSS化までに修正が入る？


