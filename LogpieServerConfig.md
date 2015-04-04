Install mysql on EC2 instance:
http://samstarling.co.uk/2010/10/installing-mysql-on-an-ec2-micro-instance/

Using iptable to forward 80 to 8080
http://stackoverflow.com/questions/12464926/linux-in-ec2amazon-cannot-use-port-80-for-tomcat

Connect to ec2 instance:
cd <LogpieShopping root folder>
sudo ssh 54.213.159.70 -i LogpieShopping.pem -l ec2-user

Dump mysql database
mysqldump -u root -p --databases Logpie > logpie<date-time>.sql

Adding a new proxy:
<connect to ec2 instance>
mysql -u root -p
<enter password>
INSERT INTO `Logpie`.`Admins` (`AdminId`, `AdminName`, `AdminPassword`, `AdminEmail`, `AdminQQ`, `AdminWechat`, `AdminPhone`, `AdminIdentityNumber`) VALUES (NULL, 'name', 'password', 'email', 'qq', 'wechat', 'phone', 'id number');
