Note: my web server was set up was on a Raspberry Pi 3 running Raspbian Jessie 4.4

1. install apache2, php and mysql if this is not already done. Instructions for setting up on a Raspberry Pi: https://www.raspberrypi.org/learning/lamp-web-server-with-wordpress/worksheet/
(stop before downloading wordpress)  
2. in mysql, create a database called pricewatch (`CREATE DATABASE pricewatch; use pricewatch;`) and add the following table:  
CREATE TABLE \`items\` (
  \`link\` varchar(300) NOT NULL,
  \`id\` int(10) NOT NULL AUTO_INCREMENT,
  PRIMARY KEY (\`id\`),
  KEY \`id\` (\`id\`)
);
3. add a user to mysql that has read/write access to this table, and put their credentials in /var/www/lib/cred.php in this format (replace user and pass):  
`<?php
$user = 'user';
$password = 'pass';
?>`  

4. put the files in this repo somewhere in /var/www/html  

![](https://photos.google.com/share/AF1QipNNME_FEyr5rHPeW-oNHHB6hAm63NGu7P0IzyVzGkmOZmDxewyRce_aJzNtuGiYbw/photo/AF1QipMNt7dudsCM6YjOHgEIggKRpf6neJMkEH68aQDP?key=elhzeFRNNV9ZVk1NLXJtTl9BYnZ4dWlsb0c0aWtn)