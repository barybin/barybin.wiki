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









