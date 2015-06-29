###OpenFlow Patch Manager(OFPM) REST API  

- - -
#####URI  
`http://<OFMサーバIP>:<ポート>/ofpm/logical_topology`  

* * *
#####Method
|Method name|Description|
|---|---|
|GET|論理トポロジ情報を取得|
|PUT|論理トポロジ情報を更新|

* * *
#####Request parameters（GET）			

|Parameter Name|Value|Description|
|---|---|---|
|deviceNames|デバイス名を指定||

* * *
#####Request parameters（PUT）  

|Parameter Name|Value|Description|
|---|---|---|
|nodes|-||
| ports|||
|  ofpPortLink|||
|    deviceName|||
|    portName|||
|    portNumber|||
|  deviceName|||
|  deviceName|||
|  deviceType|||
|links|
| deviceName|||
| portName|||
| portNumber|||


* * *
#####Request sample（GET）
http://127.0.0.1:18080/ofpm/logical_topology?deviceNames=CENTEC_V350 SW_03&tokenId=aaa	
  
* * *
#####Request sample（PUT） 
http://127.0.0.1:18080/ofpm/logical_topology 
 
    {  
       tokenId:"aaa",  
       nodes: [	
           {  
               "ports": [  
                   {  
                       "ofpPortLink": {  
                           "deviceName": "CENTEC_V350_LEAF5",  
                           "portName": "eth-0-18",  
                           "portNumber": 18  
                       },  
                       "portName": "Port6",  
                       "portNumber": 6  
                   },  
                   {  
                       "ofpPortLink": {  
                           "deviceName": "CENTEC_V350_LEAF5",  
                           "portName": "eth-0-17",  
                           "portNumber": 17  
                       },  
                       "portName": "Port5",  
                       "portNumber": 5  
                   }  
               ],  
               "deviceName": "NETGEAR_GS116_HUB01",  
               "deviceType": "Switch"  
           }  
       ],  
       "links": [  
           {  
               "link": [  
                   {  
                       "deviceName": "NETGEAR_GS116_HUB01",  
                       "portName": "Port5",  
                       "portNumber": 5  
                   },  
                   {  
                       "deviceName": "NTTCom-work2",  
                       "portName": "LAN4"  
                   }  
               ]  
           },  
           {  
               "link": [  
                   {  
                       "deviceName": "NETGEAR_GS116_HUB01",  
                       "portName": "Port1",  
                       "portNumber": 1  
                   },  
                   {  
                       "deviceName": "NTTCom-work1",  
                       "portName": "LAN3"  
                   }  
               ]  
           }  
       ]  
    }  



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
  