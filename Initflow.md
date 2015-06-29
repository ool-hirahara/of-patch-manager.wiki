###OpenFlow Patch Manager(OFPM) REST API  
フロー初期設定

- - -
#####URI  
`htttp://<OFMサーバIP>:<ポート>/ofpm/device_mng/initFlow`

* * *
#####Method
|Method name|Description|
|---|---|
|POST|フロー初期設定|

* * *
#####Request parameters（POST）  

|Parameter Name|Value|Description|
|---|---|---|
|datapathid|swのdatapath_id(16桁)を指定||

* * *
#####Request sample（POST）
http://127.0.0.1:18080/ofpm/device_mng/initFlow　　	
    {  
        'datapathId': '5e3e089e0161649a'  
    }  

* * *
#####Response（POST）
|Parameter name|Value|Description|
|---|---|---|
|status|HTTPステータスコード|応答される値については別シート参照|
|nessage|HTTPメッセージ|エラーメッセージが格納される。|

* * *
#####Response sample（POST）
    {  
      status:200  
    }  
