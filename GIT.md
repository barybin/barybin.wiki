# Список маршрутов
route -n 
# бекап
sudo cp /etc/network/interfaces interfaces.backup
# 
sudo nano interfaces

auto eth0
iface eth0 inet static
adderess 192.168.1.78
netmask 255.255.255.0
geteway 192.168....

### client
nano /etc/client

ip имя_domen_server

### если нужно установить shh-server
sudo apt-get install openssh-server

### sudo nano /etc/ssh/sshd_config
### изменить параметр
PasswordAuthentication no

sudo restart ssh

sudo adduser git
sudo adduser git
su git
cd
mkdir .ssh 
chmod 700 .ssh
touch .ssh/authorized_key
chmod 600 .ssh/authorized_key

##client
ssh-keygen
cd ~/.ssh
ls
sudo cp id_rsa.pub

### server
cat id_rsa.pub
cat id_rsa.pub >> ~/.ssh/authorized_key
exit

## client

###server
cat /etc/shells
which git-shell
###/usr/bin/git-shell
nano /etc/shells
usr/bin/git-shell
sudo chsh git
### Login ..... : /usr/bin/git-shell

cd /opt
sudo mkdir git
cd git
sudo mkdir project-name.git
cd project-name.git/
sudo git init --bare
cd /opt
sudo chown -R git:git git

## client
sudo apt-get install git
git config --global user.name "Joe Bloggs"
git config --global user.email lay@keaz.ru
git config --global core.editor gedit
mkdir develop
cd develop/
mkdir progect
cd progect
git init
touch README f.c f1.h
git add .
git commit -m 'init commit'
git remote add origin git@gitserver:/opt/git/progect-name.git
git push origin master
sudo apt-get install git-gui

### http://cccp-blog.com/koding/sozdayom-git-server-svoimi-rukami


















### Обновление git
#### Обновление данных 
git pull 
#### Обновление данных из определенной ветки 
git pull origin name_branche 

### Восстановление git
git checkout -- ./ && git pull

### Добавление изменений в комит git
#### Добавить все файлы 
git add .
### Добавить указанные файлы
git add file1 ... fileN

### Удаление git
#### Удаление файлов из комита 
git rm  file1 ... fileN  
git rm Docum/\*.txt
#### Удаление файла из комита и с жесткого диска 
git rm -f file1 ... fileN

### Комит в локальный репозиторий 
#### Комит файлов команд (git add/rm)
git commit "примечание"
#### Автоматическая переиндексация в файлах проекта. Новые файлы НЕ индексируются. Удаление файлов учтено.
git commit -a -m "примечание имя комита"

### Ветки
#### Создание ветви локально 
git checkout -track -b name_new_branch origin/master
git checkout -b name_new_branch
#### Создание удаленной ветви 
git push origin local_branch_name:remote_branch_name
#### Переименование ветки
git branch -m old_name new_name 
#### Удалить ветвь
git branch -d name_branch
### ОБЪЕДИНЕНИЕ
git checkout master
git merge name_new_branch // (локально) ветвь добавили к ветви master
#### Забирает изменения из ветки на удаленном сервере и проводит слияние с активной веткой
git pull origin name_new_branch



### Конфликты слияния 
#### Информация о файла вызвавших конфликт 
git status
> > index.html: needs merge
> > /# On branch master
> > /# Changes not staged for commit:
> > /#   (use "git add <file>..." to update what will be committed)
> > /#   (use "git checkout -- <file>..." to discard changes in working directory)
> > /#
> > /#   unmerged:   index.html
> > /#
_Git добавляет стандартные маркеры к файлам, которые имеют конфликт, так что вы можете открыть их вручную и разрешить эти конфликты. Ваш файл содержит секцию, которая выглядит примерно так:_
> > <<<<<<< HEAD:index.html
> > <div id="footer">contact : email.support@github.com</div>
> > =======
> > <div id="footer">
> >   please contact us at support@github.com
> > </div>
> > >>>>>>> iss53:index.html
_В верхней части блока (всё что выше =======) это версия из HEAD (вашей ветки master, так как именно на неё вы перешли перед выполнением команды merge), всё, что находится в нижней части — версия в iss53. Чтобы разрешить конфликт, вы должны либо выбрать одну из этих частей, либо как-то объединить содержимое по своему усмотрению. Например, вы можете разрешить этот конфликт заменой всего блока, показанного выше, следующим блоком:_
> > <div id="footer">
> > please contact us at email.support@github.com
> > </div>
_Это решение содержит понемногу из каждой части, и я полностью удалил строки <<<<<<<, ======= и >>>>>>>. После того как вы разобрались с каждой из таких секций в каждом из конфликтных файлов, выполните git add для каждого конфликтного файла._

git add

#### Конфликт бинарных файлов
##### Чтобы использовать свой вариант файла, вводим команду:

git checkout --ours binary.dat
git add binary.dat
##### Если мы выбираем версию из вливаемой ветки:
git checkout --theirs binary.dat
git add binary.dat

https://git-scm.com/book/ru/v1/%D0%92%D0%B5%D1%82%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B2-Git-%D0%9E%D1%81%D0%BD%D0%BE%D0%B2%D1%8B-%D0%B2%D0%B5%D1%82%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D1%8F-%D0%B8-%D1%81%D0%BB%D0%B8%D1%8F%D0%BD%D0%B8%D1%8F






### Поместить файл удаленного репозиторий
#### Изменения в заданную ветвь
git push origin name_branche
#### Поместить изменения 
git push

### Откат 
#### Вернуть файл на состояние последнего комита (локально)
git checkout -- file.txt
#### Откатиться к предыдущей сохраненной версии 
git reset --hard

### Состояние проекта 
git status 
 





