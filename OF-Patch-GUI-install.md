* * *

Note:The installation of the OF-Patch GUI is not required.

##Install OF-Patch GUI  

    cd /tmp  
    git clone git://github.com/of-patch-gui  
    sudo cp -rp  /tmp//of-patch-gui/ofc/ /var/www/html  

####Modify config file

`sudo vi /var/www/html/ofc/ryu/ctrl/ofp/common/Definition.js`  

Edit as follows:  

    var OFPM_URL = "http://localhost:18080/ofpm";  

####Operation check

`tail -f /var/log/`  
★ログファイルの場所がわからないので確認する  
　ブラウザのコンソールから確認？  

Check  the following message is output:  

    <ログ内容を記載>  