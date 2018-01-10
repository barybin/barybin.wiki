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
git merge name_new_branch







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
 





