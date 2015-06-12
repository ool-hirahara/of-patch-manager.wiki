「★」で始まる行は記載方針を検討中です。

===========================================-

##Prerequisites
####Install tomcat7

    sudo apt-get install tomcat7  
    sudo apt-get install tomcat7-docs tomcat7-admin

####Install apache2

`sudo apt-get install apache2`

##Set up OrientDB
Download OrientDB from http://orientdb.com/ .

_Note:_  
You will need **previous version 1.7.9**.

####Create user for OrientDB

    sudo useradd -d /opt/orientdb -M -r -s /bin/false -U orientdb

####Install OrinetDB
    sudo unzip orientdb-community-1.7.9.zip -d /opt  
    cd /opt  
    sudo ln -s orientdb-community-1.7.9 orientdb  
    sudo chown -R orientdb.orientdb orientdb*  
    sudo chmod 775 /opt/orientdb/bin  
    sudo chmod 775 /opt/orientdb/log  
    sudo chmod g+x /opt/orientdb/bin/*.sh  

####Modify config file
    sudo vi /opt/orientdb/config/orientdb-server-config.xml  

Add the following line in "\<users\>" section.

    <user name="admin" password="admin" resources="*"/>  

####Modify init file
    sudo cp /opt/orientdb/bin/orientdb.sh /etc/init.d/  
    sudo sed -i "s|YOUR_ORIENTDB_INSTALLATION_PATH|/opt/orientdb|;s|USER_YOU_WANT_ORIENTDB_RUN_WITH|orientdb|"  /etc/init.d/orientdb.sh
    sudo vi /etc/init.d/orientdb.sh  

Edit as follows:  

    #su -c "cd \"$ORIENTDB_DIR/bin\"; /usr/bin/nohup ./server.sh 1>../log/orientdb.log 2>../log/orientdb.err &" - $ORIENTDB_USER  
    sudo -u $ORIENTDB_USER sh -c "cd \"$ORIENTDB_DIR/bin\"; /usr/bin/nohup ./server.sh 1>../log/orientdb.log 2>../log/orientdb.err &"  
    #su -c "cd \"$ORIENTDB_DIR/bin\"; /usr/bin/nohup ./shutdown.sh 1>>../log/orientdb.log 2>>../log/orientdb.err &" - $ORIENTDB_USER  
    sudo -u $ORIENTDB_USER sh -c "cd \"$ORIENTDB_DIR/bin\"; /usr/bin/nohup ./shutdown.sh 1>>../log/orientdb.log 2>>../log/orientdb.err &"  

####Set up OrientDB
    sudo /etc/init.d/orientdb.sh start  
    sudo /etc/init.d/orientdb.sh status  
    sudo /opt/orientdb/bin/console.sh  
    orientdb> create database remote:127.0.0.1/of-patch admin admin plocal  

★IPを書く箇所はどう書く？  

    orientdb> disconnect  
    orientdb> connect remote:192.168.56.101/of-patch admin admin  
    orientdb> import database <exportしたDBファイル> -preserveClusterIDs=true  

★exportしたDBファイルは汎用的なものを媒体として置いておくほうがよい？  

    orientdb> info  
    orientdb> disconnect  
    orientdb> exit  
    sudo /etc/init.d/orientdb.sh stop  
    sudo /etc/init.d/orientdb.sh status  

####Modify OrientDB user
    sudo usermod -a -G orientdb tomcat7  
    sudo chmod -R g+w /opt/orientdb/databases/of-patch  

##Install OF-Patch manager

Download ofpm package from https://github.com/oolorg/ool-ofp-manager .  
★ここでMavenによるビルドが必要になるが、
　最初からビルド済みのWarファイルを置いておくことは可能？

    sudo mkdir /var/lib/tomcat7/webapps/ofpm  

####Modify ofpm.properties
    sudo vi /var/lib/tomcat7/webapps/ofpm/WEB-INF/classes/ofpm.properties  

Edit as follows:

      db.url=jdbc:orient:plocal:/opt/orientdb/databases/of-patch  
      db.user=admin  
      db.password=admin  

####Make directory for ofpmlog

    sudo mkdir /var/log/ofpm  
    sudo chown tomcat7.tomcat7 /var/log/ofpm  


##Configuring Apache and Tomcat

Create "ofpm.conf" as follows:

`sudo vi /etc/apache2/site-available/ofpm.conf`  

      Listen 18080  
      <VirtualHost *:18080>  
        <Location / >  
          ProxyPass ajp://<ofpm server IP>:18009/  
          Header set Access-Control-Allow-Origin *  
          Header set Access-Control-Allow-Headers Content-Type  
          Header set Allow GET,POST,PUT,DELETE,OPTIONS  
          Header set Access-Control-Allow-Methods GET,PUT,POST,DELETE,OPTIONS  
        </Location>  
      </VirtualHost>  

####Modify apache2

    sudo a2enmod headers  
    sudo a2enmod proxy_ajp  
    sudo a2ensite ofpm  
    sudo service apache2 restart  
    sudo cd /var/lib/tomcat7/conf  

`sudo vi server.xml`  

Edit as follows:

`<Connector port="18009" protocol="AJP/1.3" redirectPort="8443" />`  

`sudo service tomcat7 restart`  

★上記まででインストール自体は終わり。  
　RESTでDB情報を登録するところは別のReadmeに記載する？


