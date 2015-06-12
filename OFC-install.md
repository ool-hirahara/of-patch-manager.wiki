「★」で始まる行は記載方針を検討中です。

* * *

##Prerequisites

####Install ryu

★ryuのインストールページへのリンクを張ればよい？  
　（OSSなので勝手にそういうことしても大丈夫？）   
★もしくはインストール手順を記載する？コマンド的には10行くらい。

You will need the following installed in your environment that runs ofc  

    sudo pip install httplib2  
    sudo pip install unirest  

##Install ofc

Download ofc package from https://github.com/oolorg/ool-ofc .  

    sudo unzip ool-ofc-master.zip /usr/local/lib/ofp-ofc_ryu  

####Modify config file

`sudo vi /usr/local/lib/ofp-ofc_ryu/conf/ofp-ofc.conf`  

Edit as follows:

    log_dir = "/var/log/ofp-ofc-ryu"  
    log_file = "ofc.log"  
    ofpm_set_flow_url = "http://<ofpmサーバIP>:18080/ofpm/logical_topology/setFlow"  
    ofpm_init_flow_url = "http://<ofpmサーバIP>:18080/ofpm/logical_topology/initFlow"  

★<ofpmサーバIP>はどう表現する？

####Modify init file

`sudo cp /usr/local/lib/ofp_ofc_ryu/bin/ofp-ofc-ryu /etc/init.d`  

★現状のgithubにはbinディレクトリがない（起動ファイルもない）ので  
  githubに登録するなど作業が必要。

    cd /etc/init.d  
    chmod 755 ofp-ofc-ryu  
    sudo vi /usr/local/lib/ofp_ofc_ryu/bin/ofp-ofc-ryu  

Edit as follows:  

    WSGI_PORT=28080  
    WSGI_HOST="192.168.56.101"  
    APPDIR=/usr/local/lib/ofp_ofc_ryu  
    sudo update-rc.d ofp-ofc-ryu defaults  










