Amazon Web Services (AWS) Tutorial
AWS solution-architect-tutorial by sunil dhiman

How to install Web-Server in Linux-Based Instances
Note:- If you are a Root User then you don't need to write `sudo` before the command line.

sudo yum install httpd -y
sudo service httpd start
sudo service httpd status
Now here your server is started. If you want to live your own application, PHP file, or HTML file then you can go for it. For example: as an HTML File, then

sudo vim  /var/www/html/index.html
sudo chkconfig httpd on 
Now your file will be uploaded, you can search through your Server Public IP Address