物理接続  

- - -
#####URI  
`htttp://<OFMサーバIP>:<ポート>/ofpm/device_mng/connect`

* * *
#####Method
|Method name|Description|
|---|---|
|POST|物理リンク接続|

* * *
#####Request parameters（POST）  

|Parameter Name|Value|Description|
|---|---|---|
|links|-||
|　band|帯域幅を指定||
|　link|-||
|　　deviceName|デバイス名||
|　　portName|ポート名||
|　　portNumber|ポート番号||

* * *
#####Request sample（POST）
`http://127.0.0.1:18080/ofpm/device_mng/connect`  

    {  
        links:[  
          {  
          band:"1024",  
          link:[  
              {  
                  deviceName:"ooltss",  
                  portName:"eht0"  
              },  
              {  
                  deviceName:"C-Plane_SW01",  
                  portName:"eth-0-23"  
              }  
           ]  
         }  
      ]  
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

