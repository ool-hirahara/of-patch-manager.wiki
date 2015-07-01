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
#####Request parameters（GET）			

|Parameter Name|Value|Description|
|---|---|---|
|portName|ポート名を指定||
|portNumber|ポート番号を指定||
|band|帯域幅情報を指定<br>・10Gbps<br>・1GBps||

* * *
#####Request sample（POST）
`http://127.0.0.1:18080/ofpm/device_mng/port/NETGEAR_GS116_HUB01`  

    {			
       'portName':'Port1',			
       'portNumber':1			
       'band':'10Gbps'			
    }			

* * *
#####Response（POST）
|Parameter name|Value|Description|
|---|---|---|
|status|HTTPステータスコード|応答される値については[別シート](https://github.com/ool-hirahara/of-patch-manager/wiki/%28Status-%26-Message%29)参照|
|nessage|HTTPメッセージ|エラーメッセージが格納される。|

* * *
#####Response sample（POST）
    {  
      status:200  
    }  
