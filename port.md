###OpenFlow Patch Manager(OFPM) REST API  

ポートの生成

- - -
#####URI  

`http://<OFMサーバIP>:<ポート>/ofpm/device_mng/port/{deviceName}`

* * *
#####Method
|Method name|Description|
|---|---|
|POST|デバイスの生成|

* * *
#####Request parameters（POST）  

|Parameter Name|Value|Description|
|---|---|---|
|portName|ポート名を指定||
|portNumber|ポート番号を指定||
|band|帯域幅情報を指定<br>・10Gbps<br>・1GBps||

* * *
#####Request parameters（GET）			
※None parameter

* * *
#####Request sample（POST）
http://172.16.1.8:18080/ofpm/  

    {  
      
    }

* * *
#####Request sample（GET）  
http://172.16.1.8:18080/ofpm/  

* * *
#####Response（POST）
|Parameter name|Value|Description|
|---|---|---|
||||

* * *
#####Response（GET）
|Parameter name|Value|Description|
|---|---|---|
|||

* * *
#####Response sample（POST）
    {  
      status:200  
    }  

* * *
#####Response sample（GET）  
    {
      "status": 200
    }  
  