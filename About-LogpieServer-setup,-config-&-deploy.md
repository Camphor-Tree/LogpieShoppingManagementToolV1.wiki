* **Setup EC2 instance**

Security config:
HTTP
TCP
80
0.0.0.0/0

Custom TCP Rule
TCP
8080
0.0.0.0/0

SSH
TCP
22
0.0.0.0/0

All ICMP
All
N/A
0.0.0.0/0

* **change the permission for pem file**

chmod 400 xxx.pem

* **Install mysql on EC2 instance:**
1. http://samstarling.co.uk/2010/10/installing-mysql-on-an-ec2-micro-instance/

`sudo yum install mysql

sudo yum install mysql-server

sudo yum install mysql-devel

sudo chgrp -R mysql /var/lib/mysql

sudo chmod -R 770 /var/lib/mysql

sudo service mysqld start

By this stage, you’ll have MySQL installed and the service started. The next step is to set a password for the root user:

/usr/bin/mysqladmin -u root password yourpasswordhere`

* **Using iptable to forward 80 to 8080**
1. http://stackoverflow.com/questions/12464926/linux-in-ec2amazon-cannot-use-port-80-for-tomcat

sudo /sbin/iptables -A INPUT -i eth0 -p tcp --dport 80 -j ACCEPT

sudo /sbin/iptables -A INPUT -i eth0 -p tcp --dport 8080 -j ACCEPT

sudo /sbin/iptables -A PREROUTING -t nat -i eth0 -p tcp --dport 80 -j REDIRECT --to-port 8080

* **Install Tomcat**
sudo yum install tomcat7

* **Tomcat configuration file path**
/usr/share/tomcat7/conf

* **Download file from server**
scp -i LogpieEC2_2016.pem ec2-user@<OLD EC2 instance IP>:/usr/share/tomcat7/conf/server.xml ./server.xml

* **Send file to server**
sudo scp -i LogpieEC2_2017.pem <file Path> ec2-user@<New EC2 instance IP>:/home/ec2-user/


* **Connect to ec2 instance:**
1. cd LogpieShopping root folder
1. sudo ssh 54.213.159.70 -i LogpieShopping.pem -l ec2-user

* **Dump mysql database**
1. mysqldump -u root -p --databases Logpie > logpie<date-time>.sql

* **Adding a new proxy:**
1. connect to ec2 instance
1. mysql -u root -p
1. <enter password>
1. INSERT INTO `Logpie`.`Admins` (`AdminId`, `AdminName`, `AdminPassword`, `AdminEmail`, `AdminQQ`, `AdminWechat`, `AdminPhone`, `AdminIdentityNumber`) VALUES (NULL, 'name', 'password', 'email', 'qq', 'wechat', 'phone', 'id number');

* **Deploy WAR to remote server**
1. Pull the remote branch "prod", cherry-pick the last commit in that branch onto your latest change.
2. If you are using eclipse, you can need to refresh your project, right click the project => export => to WAR

3. You can add the following script to your bash alias:(~/.bash_profile)
1. alias logpiep="cd <LogpieShopping directory>; sudo scp -i LogpieShopping.pem <LogpieShopping.war path> ec2-user@54.213.159.70:/var/lib/tomcat7/webapps/; sudo ssh 54.213.159.70 -l ec2-user -i LogpieShopping.pem 'sudo sh ./push.sh;'"

Note: push.sh is a shell script in the server which will stop the tomcat7, mv the war to ROOT.war to finish the auto-deploy and restart the tomcat7 service

* **Trouble Shooting**
If you deployed the jar and find t.logpie.com shows the empty page.
The localhost-<date>.log shows something like:
java.lang.UnsupportedClassVersionError: com/logpie/shopping/management/security/LogpieCrossSiteScriptingFilter : Unsupported major.minor version 52.0 (unable to load class com.logpie.shopping.management.security.LogpieCrossSiteScriptingFilter)
	at org.apache.catalina.loader.WebappClassLoader.findClassInternal(WebappClassLoader.java:2961)
	at org.apache.catalina.loader.WebappClassLoader.findClass(WebappClassLoader.java:1210)
	at org.apache.catalina.loader.WebappClassLoader.loadClass(WebappClassLoader.java:1690)
	at org.apache.catalina.loader.WebappClassLoader.loadClass(WebappClassLoader.java:1571)
	at org.apache.catalina.core.DefaultInstanceManager.loadClass(DefaultInstanceManager.java:506)
	at org.apache.catalina.core.DefaultInstanceManager.loadClassMaybePrivileged(DefaultInstanceManager.java:488)
	at org.apache.catalina.core.DefaultInstanceManager.newInstance(DefaultInstanceManager.java:115)
	at org.apache.catalina.core.ApplicationFilterConfig.getFilter(ApplicationFilterConfig.java:258)
	at org.apache.catalina.core.ApplicationFilterConfig.<init>(ApplicationFilterConfig.java:105)
	at org.apache.catalina.core.StandardContext.filterStart(StandardContext.java:4830)
	at org.apache.catalina.core.StandardContext.startInternal(StandardContext.java:5510)
	at org.apache.catalina.util.LifecycleBase.start(LifecycleBase.java:150)
	at org.apache.catalina.core.ContainerBase.addChildInternal(ContainerBase.java:901)
	at org.apache.catalina.core.ContainerBase.addChild(ContainerBase.java:877)
	at org.apache.catalina.core.StandardHost.addChild(StandardHost.java:649)
	at org.apache.catalina.startup.HostConfig.deployWAR(HostConfig.java:1081)
	at org.apache.catalina.startup.HostConfig$DeployWar.run(HostConfig.java:1877)
	at java.util.concurrent.Executors$RunnableAdapter.call(Executors.java:471)
	at java.util.concurrent.FutureTask.run(FutureTask.java:262)
	at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1145)
	at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:615)
	at java.lang.Thread.run(Thread.java:745)

It is because the project in your eclipse is not configured to backward-compatible with Java1.7. (Our remote linux server is using Java 1.7).

Right click your project=>Properties=>Goto "Java Compiler"=>set Compiler compliance level to 1.7 =>Then goto "Project Facets"=> Set java to 1.7