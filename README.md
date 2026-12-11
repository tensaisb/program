![Описание](images.jpg)

Практическое задание 9. Git
Оценка 3
 
Настройка git: имя, почта, редактор
 
git status: README.md в stage, коммитов ещё нет
 
git log
 
git status, git add sort.c, git status
 
Правка файла, commit, status (изменение не в stage), git log
 
git add, commit "Add comment 2", git push
 
git status: чистое дерево; после правки файла - modified
 
git add, status (staged), ещё правка, commit, status
 
git log
 
git push: успешно
Оценка 4
 
git diff
 
git diff --staged пустой; git status: sort.c не в stage
 
После git add: git diff пустой, git diff --staged показывает изменения
 
Фрагмент diff: число удалено, {4, 2, 0} → {4, 2}
 
 
git diff --staged
 
git status: sort.c и в staged, и в not staged
 
git restore –staged, status, add, commit
 
git log
 
git restore sort.c, содержимое файла
 
Конец sort.c; git status: чистое дерево
 
git push -u origin mybranch
Ветки и ff-merge
 
greeting.txt: два коммита
 
Ветка feature/uppercase: status, HELLO, commit
 
git branch, git log --oneline --graph --all
 
master: cat greeting.txt - hello
 
git diff master feature/uppercase
 
git merge feature/uppercase
 
cat greeting.txt после merge
 
Удаление ветки feature/uppercase
 
git merge mybranch, git log --oneline --graph --all
 
git push master
 
Push отчёта

