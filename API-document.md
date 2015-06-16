##OpenFlow Patch Manager(OFPM) REST API  

デバイスの生成／デバイスリスト読み出し  

####URI  
htttp://<OFMサーバIP>:<ポート>/ofpm/device_mng			

####メソッド
|メソッド名|説明|
|---|---|
|POST|デバイスの生成|
|GET|デバイスリスト読み出し |

#####リクエストパラメータ（POST）  
パラメータはJSON形式  

|パラメータ名|値|必須|説明|
|---|---|---|---|
|deviceName|デバイス名を指定|○||
|deviceTpye|デバイスタイプを指定|○||
|datapathId|SWのdatapath_idを指定|||
|ofcIp|対象機器を管理しているofcのIpアドレス情報|||

####リクエストパラメータ（GET）			
※パラメータはなし

####リクエストサンプル（POST）
http://172.16.1.8:18080/ofpm/device_mng			

    {  
      'deviceName':'NETGEAR_GS116_HUB01',  
      'deviceType':'Switch',  
      'datapathId':'',  
      'ofcIp':''  
    }

####リクエストサンプル（GET）  
http://172.16.1.8:18080/ofpm/device_mng  

####レスポンス（POST）
|パラメータ名|値|必須|説明|
|---|---|---|---|
|status|HTTPステータスコード|○|応答される値については別シート参照|
|message|HTTPメッセージ||エラーメッセージが格納される。|



