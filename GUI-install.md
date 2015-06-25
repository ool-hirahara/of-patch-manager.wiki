「★」で始まる行は記載方針を検討中です。

* * *

##Install OF-Patch GUI  

    ★ /tmpでgit cloneしてそれを使う手順（仮）  
    cd /tmp  
    git clone git://github.com/of-patch-gui  
    sudo cp -rp  /tmp//of-patch-gui/ofc/ /var/www/html  

####Modify config file

`sudo vi /var/www/html/ofc/ryu/ctrl/ofp/common/Definition.js`  

Edit as follows:  

    var OFPM_URL = "http://localhost:18080/ofpm";  

