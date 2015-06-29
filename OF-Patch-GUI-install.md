* * *

##Install OF-Patch GUI  

★GUIはインストールがmustではないということを注意書きする。(Note)  


    cd /tmp  
    git clone git://github.com/of-patch-gui  
    sudo cp -rp  /tmp//of-patch-gui/ofc/ /var/www/html  

####Modify config file

`sudo vi /var/www/html/ofc/ryu/ctrl/ofp/common/Definition.js`  

Edit as follows:  

    var OFPM_URL = "http://localhost:18080/ofpm";  


★バージョン情報をログで確認する（正常性確認）
