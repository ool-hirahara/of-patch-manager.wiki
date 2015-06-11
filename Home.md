これはテストです。

===========================================-

##Prerequisites
###Tomcat7 install

`sudo apt-get install tomcat7`  
`sudo apt-get install tomcat7-docs tomcat7-admin`

##Set up OrientDB
Download OrientDB from http://orientdb.com/ .

_Note:_
You will need previous version 1.7.9.

###Create user for OrientDB
<code>
sudo useradd -d /opt/orientdb -M -r -s /bin/false -U orientdb
</code>

###Set up OrinetDB
`sudo unzip orientdb-community-1.7.9.zip -d /opt`  
`cd /opt`  
`sudo ln -s orientdb-community-1.7.9 orientdb`  
`sudo chown -R orientdb.orientdb orientdb*`  
`sudo chmod 775 /opt/orientdb/bin`  
`sudo chmod 775 /opt/orientdb/log`  
`sudo chmod g+x /opt/orientdb/bin/*.sh`  

###Modify config file
'sudo vi /opt/orientdb/config/orientdb-server-config.xml'  

Add the following line in "\<users\>" section.

'\<user name="admin" password="admin" resources="*"/>'  





