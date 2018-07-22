###https://www.youtube.com/watch?v=6SXH_ftKWDg

cd /tmp/
curl -O http://vestacp.com/pub/vst-install.sh
sudo shmod +x ./vst-install.sh
sudo bash vst-install.sh

### Для домена
### LET’S ENCRYPT SSL http://www.servermom.org/install-lets-encrypt-certificate-vestacp/
cd /usr/local
apt-get install git -y
git clone https://github.com/certbot/certbot.git
git clone https://github.com/letsencrypt/letsencrypt.git
git clone https://github.com/interbrite/letsencrypt-vesta.git
mkdir -p /etc/letsencrypt/webroot
ln -s /usr/local/letsencrypt-vesta/letsencrypt.conf /etc/apache2/conf.d/letsencrypt.conf
ln -s /usr/local/letsencrypt/letsencrypt-auto /usr/local/bin/letsencrypt-auto
ln -s /usr/local/letsencrypt-vesta/letsencrypt-vesta /usr/local/bin/letsencrypt-vesta
service apache2 restart
##letsencrypt-vesta username domain
## Example:
letsencrypt-vesta admin servermom.xyz

### also really suggest you to read the full documentation of the script at Github page. For instance if you want to install SSL on multiple Vesta users and websites then basic command is :
#sudo letsencrypt-vesta [-m email] [-u] user1 [domainlist1] [...-u userN [domainlistN]]

#### После этого  (заработало)
 nano /home/admin/conf/web/cloud.lazergrafiks.ru.nginx.conf
###под строкой server_name вписываем код, указанный ниже (вместо domain.com указываем ваш сайт)
return 301 https://domain.com$request_uri;
return 301 https://cloud.lazergrafiks.ru$request_uri;

## НАСТРОЙКА NGINX
https://webhamster.ru/mytetrashare/index/mtb0/14991534418vkti2e3xh

## НАСТРОЙКА APACHE
http://blog.sedicomm.com/2017/08/03/nastrojka-https-besplatnyj-sertifikat-let-s-encrypt-i-virtualnyj-ssl-hosting-na-apache/

????????? Доп информация проверить ????
(Note: mydomain.com must be accessible from the internet, domain must point to IP of your server)
Here are the steps:
CODE: SELECT ALL
cd /root
git clone https://github.com/letsencrypt/letsencrypt
cd letsencrypt
./letsencrypt-auto --help
Then run:
CODE: SELECT ALL
./letsencrypt-auto certonly --renew-by-default --webroot -w /home/admin/web/[YOUR-HOSTNAME]/public_html -d [YOUR-HOSTNAME]
If succeed, this procedure will create folder /etc/letsencrypt/live/mydomain.com with cert.pem and privkey.pem files.
Now replace self-signed SSL with newly created SSL:
CODE: SELECT ALL
cp /etc/letsencrypt/live/mydomain.com/cert.pem /usr/local/vesta/ssl/certificate.crt
cp /etc/letsencrypt/live/mydomain.com/privkey.pem /usr/local/vesta/ssl/certificate.key
Finaly, restart VestaCP:
CODE: SELECT ALL
service vesta restart
That's it.
P.S.
To renew SSL, every 2 months run via cron:
CODE: SELECT ALL
cd /root/letsencrypt
git pull
./letsencrypt-auto certonly --renew-by-default --webroot -w /home/admin/web/[YOUR-HOSTNAME]/public_html -d [YOUR-HOSTNAME]
cp /etc/letsencrypt/live/mydomain.com/cert.pem /usr/local/vesta/ssl/certificate.crt
cp /etc/letsencrypt/live/mydomain.com/privkey.pem /usr/local/vesta/ssl/certificate.key
sudo service vesta restart
???????

??? Косяк ?????
   To fix these errors, please make sure that your domain name was
   entered correctly and the DNS A/AAAA record(s) for that domain
   contain(s) the right IP address.

// У меня не был указан IP адрес основного домена 





### GitLab https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-gitlab-on-ubuntu-16-04 https://www.digitalocean.com/community/tutorials/how-to-secure-gitlab-with-let-s-encrypt-on-ubuntu-16-04
sudo apt-get update
sudo apt-get install ca-certificates curl openssh-server postfix

cd /tmp
curl -LO https://packages.gitlab.com/install/repositories/gitlab/gitlab-ce/script.deb.sh
chmod +x script.deb.sh
sudo /tmp/script.deb.sh
sudo apt-get install gitlab-ce

#### Если надо добавить права для фаервола 

sudo add-apt-repository ppa:certbot/certbot

sudo mkdir -p /var/www/letsencrypt

sudo nano /etc/gitlab/gitlab.rb

. . .
nginx['custom_gitlab_server_config'] = "location ^~ /.well-known { root /var/www/letsencrypt; }"
. . .

sudo gitlab-ctl reconfigure


### Ключи https://git.lazergrafiks.ru
sudo certbot certonly --webroot --webroot-path=/usr/local/letsencrypt -d git.lazergrafiks.ru

sudo nano /etc/gitlab/gitlab.rb

. . .
nginx['redirect_http_to_https'] = true
. . .
nginx['ssl_certificate'] = "/etc/letsencrypt/live/your_domain/fullchain.pem"
nginx['ssl_certificate_key'] = "/etc/letsencrypt/live/your_domain/privkey.pem"
. . .








### Установка на apatch с виртуальными хостами 
https://kevingoedecke.me/2015/09/17/setup-gitlab-on-debian-7-with-existing-apache-webserver/

### https://www.digitalocean.com/community/questions/configuring-owncloud-gitlab-regular-webserver-help?comment=52996

apt-get install curl \
                openssh-server \
                ca-certificates \
                postfix

###

curl -sS https://packages.gitlab.com/install/repositories/gitlab/gitlab-ce/script.deb.sh | bash

###

apt-get install gitlab-ce
###
gitlab-ctl reconfigure
###


### Подключение хранилищ
####  	
nano /etc/gitlab/gitlab.rb
##
git_data_dirs({
 "default" => "/var/opt/gitlab/git-data",
 "storage01" => "/mnt/storage01/gitlab/git-data"
})
###
Переконфигурируем GitLab:
###
gitlab-ctl reconfigure
###
###http://blog.bissquit.com/unix/debian/ustanovka-gitlab/


### Смена порта

    sudo -e /etc/gitlab/gitlab.rb
    Change external_url from yourdomain.com to yourdomain.com:9999
    9999 -> Port you want it to run
    sudo gitlab-ctl reconfigure



<VirtualHost 172.18.220.82:8080>

    ServerName git.schetmash.com
    ServerAlias www.git.schetmash.com
  # Custom log file locations
  ErrorLog  /var/log/apache2/gitlab_error.log
  CustomLog /var/log/apache2/gitlab_access.log combined

  ProxyRequests     Off
  ProxyPreserveHost On
  ProxyPass / http://127.0.0.1:8008/
  <Location />
    ProxyPassReverse /
    Order deny,allow
    Allow from all
</Location>









### Полная инструкция 
Step 1 - Install required Ubuntu Packages

The first step is to install the packages needed for the GitLab installation. Please log in to the server as root user and upddate the Ubuntu repository.

ssh root@GitLabServer
apt-get update

Now install the packages including curl for downloading the GitLab repository, ca-certificates, and postfix for the SMTP configuration.

Install all packages with the apt command below.

sudo apt install curl openssh-server ca-certificates postfix

During postfix installation, you will be prompted about the configuration, select 'Internet Site'.

Configure Postfix on Ubuntu

and then enter the server domain name that shall be used for sending an email.

Configure Postfix hostame on ubuntu
Step 2 - Install Gitlab

In this step, we will install GitLab using the omnibus packages. Omnibus will install all packages, services, and tools required for running GitLab on your server.

Add GitLab repository with the curl command.

curl -sS https://packages.gitlab.com/install/repositories/gitlab/gitlab-ce/script.deb.sh | sudo bash

Adding GitLab Repository to Ubuntu 16.04

And then install GitLab CE Community Edition with the apt command.

sudo apt install gitlab-ce

Wait for the server to download and install the gitlab package. When the installation is complete, you will see the results as below.

Install GitLab
Step 3 - Configure Gitlab Main URL

Now we should configure the URL that will be used to access our GitLab server. I will use the domain name 'gitlab.hakase-labs.co' for the GitLab URL here (please choose your own domain name) and I'll use HTTPS for users access security.

The main configuration of GitLab is in the '/etc/gitlab' directory. Go to that directory and edit the configuration file 'gitlab.rb' with vim.

cd /etc/gitlab
vim gitlab.rb

In the GitLab configuration go to line 9 'external_url' and change the URL to your URL 'gitlab.hakase-labs.co'.

external_url 'http://gitlab.hakase-labs.co'

Save the file and exit the editor. In the next step will enable HTTPS for GitLab.

Configure GitLab main URL
Step 4 - Generate SSL Let's encrypt and DHPARAM Certificate

In this step, we will enable the HTTPS protocol for GitLab. I will use a free SSL certificates provided by let's encrypt for the gitlab domain name.

Install letsencrypt command-line tool with apt command.

sudo apt install letsencrypt -y

When the installation is complete, generate a new certificate for the gitlab domain name with the command below.

letsencrypt certonly -d gitlab.hakase-labs.co

Enter your email address for the SSL certificate renew notification.

Generate SSL Certificate on Ubuntu 16.04

Choose 'Agree' for the Let's Encrypt Terms of Services and wait.

Agreement of Letsencrypt TOS

When it's done, you will see the result below.

SSL Letsencrypt certificate has been generated

New Let's encrypt certificate files for GitLab have been generated. You can find the certificate files in the '/etc/letsencrypt/live' directory.

Next, create a new directory named 'ssl' under the GitLab configuration directory.

mkdir -p /etc/gitlab/ssl/

And generate dhparam pem files in the ssl directory with the openssl command.

sudo openssl dhparam -out /etc/gitlab/ssl/dhparams.pem 2048

Generate DHPARAM certificate with openssl

Now change the permissions of the certificate files to 600.

chmod 600 /etc/gitlab/ssl/*

The SSL Let's encrypt cert for GitLab and the DHPARAM certificate has been generated.
Step 5 - Enable Nginx HTTPS for GitLab

At this stage, we have the certificate files from Letsencrypt in '/etc/letsencrypt/live' directory and the DHPARAM certificate in the '/etc/gitlab/ssl' directory.

In this step, we will configure a GitLab to use our certificate files. Go to the '/etc/gitlab' directory, then edit 'gitlab.rb' configuration with vim.

cd /etc/gitlab/
vim gitlab.rb

Change the external url to use 'https' instead of 'http'.

external_url 'https://gitlab.hakase-labs.co'

Then add the new SSL configuration for gitlab as below.

nginx['redirect_http_to_https'] = true
nginx['ssl_certificate'] = "/etc/letsencrypt/live/gitlab.hakase-labs.co/fullchain.pem"
nginx['ssl_certificate_key'] = "/etc/letsencrypt/live/gitlab.hakase-labs.co/privkey.pem"
nginx['ssl_dhparam'] = "/etc/gitlab/ssl/dhparams.pem"

Note:

We will enable HTTP to HTTPS redirect in gitlab.

Save the file and exit vim.

Enable HTTPS on GitLab and enable Redirect HTTP to HTTPS GitLab

Now we need to run the command below as root to apply the new gitlab configuration.

sudo gitlab-ctl reconfigure

You will see the results as below.

Apply GitLab configuration has been completed

HTTPS Configuration for GitLab has been completed.
Step 6 - Configure UFW Firewall

In this step, we will enable the UFW firewall. It's already installed on the system, we just need to start the service. We will run GitLab behind the UFW firewall, so we must open the HTTP and HTTPS ports.

Enable UFW firewall with the command below.

ufw enable

The command will run ufw service and add it to start automatically at the boot time.

Next, open new ports ssh, HTTP, and HTTPS.

ufw allow ssh
ufw allow http
ufw allow https

Allowing HTTP and HTTPS UFW Firewall Ubuntu

Now check the firewall status and make sure ssh, http, and https ports is on the list.

ufw status

HTTP and HTTPS ports are configured.

Checking UFW Rules Ubuntu
Step 7 - Gitlab post-installation

GitLab has been installed to the system, and it's running behind the UFW firewall. In this step, we will do some quick settings like changing password, username and profile settings.

Open your web browser and type in the gitlab URL, mine is 'gitlab.hakase-labs.co'. You will be redirected to the HTTPS connection.

Reset GitLab root password

Reset GitLab Default Password After Installation

Now login to GitLab with user 'root' and with your password.

GitLab Login as default user root

Change Username and Profile

On the top right corner, click your profile and choose 'Profile Settings'.

Change GitLab default profile

On the profile tab, exchange the default name with your name and email with your email address. Now click 'Update Profile'.

Change Default Username and Email for GitLab

Click on the tab 'Account', change username with your own username. Then click 'Update Username'.

Chagne Default Username gitLab

Add SSH Key

Make sure you already have a key, if you do not have an SSH key, you can generate with it with the command below.

ssh-keygen

And you will get two keys, 'id_rsa' your private key and 'id_rsa.pub' your public key.

Generate new SSH Key on Ubuntu

Next, click on the tab 'SSH Key', copy the content of 'id_rsa.pub' file and paste to the key box, and click 'Add Key'.

Add SSH Key to GitLab

New SSH Key has been added.

Sign up Restrictions and Limit Settings

Click on the 'admin area' icon, and then click on the gear icon and choose 'Settings'.

Configure GitLab system

On the 'Account and Limit Settings' - you can configure max projects per user and the 'Sign-up Restrictions', you can add the domain name of your email to the white-list box.

And if all is complete, scroll to the bottom and click 'Save'.

Configure Limit Setting and Sign-up Restrictions GitLab

Basic GitLab configuration has been completed.
Step 8 - Testing

Finally, we will do some tests to ensure that our GitLab system is working properly.

Create New Project

Click the plus icon on the top to create a new project repository. Type in your project name, description, and setup the visibility settings of your project. Then click on the 'Create project' button.

GitLab Testing Create New Project

The new project has been created.

Test First Commit and Push

After the 'howtoforge' project has been created, you will be redirected to the project page. Now start adding new content to the repository. Make sure Git is installed on your computer and setup the global username and email for git with the command below.

git config --global user.name "hakase"
git config --global user.email "admin@hakase-labs.co"

Clone the Repository and add a README.md file.

git clone https://hakase@gitlab.irsyadf.me/hakase/howtoforge.git
cd howtoforge/
vim README.md

You will be asked for the 'hakase' user password. Please type the same password that you used when we accessed GitLab the first time.

Commit a new file to the howtoforge repository.

git add .
git commit -m 'Add README.md file by hakase-labs'

Next, push the change to the repository on the GitLab server.

git push origin master

Type in your password and press Enter to continue. You will see the result as below.

GitLab Testing First Commit

Now open the howtoforge project from your web browser, and you will see that the new README.md file has been added to the repository.

New GitLab Repository is working

Gitlab has been installed on a Ubuntu 16.04 Xenial Xerus server.


### https://www.howtoforge.com/tutorial/how-to-install-and-configure-gitlab-on-ubuntu-16-04/






