「★」で始まる行は記載方針を検討中です。

* * *

##Install OF-Patch GUI  

    # githubから持ってきたソースをなんとか
    sudo cp -rp ofc/ /var/www/html  

####Modify config file

`sudo vi /var/www/html/ofc/ryu/ctrl/ofp/common/Definition.js`  

Edit as follows:  

    var OFPM_URL = "http://localhost:18080/ofpm";  

