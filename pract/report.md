Отчет по практической работе: ветвление, слияние и разрешение конфликтов в Git



О проекте



Небольшая программа на Python, трекер задач. Два файла: main.py и forms.py. В forms.py лежат строки интерфейса, в main.py основная логика.



main.py

python



from forms import GREETING, MENU



def main():

&#x20;   print(GREETING)

&#x20;   print(MENU)



if \_\_name\_\_ == "\_\_main\_\_":

&#x20;   main()



forms.py

python



GREETING = "Добро пожаловать в трекер задач"

MENU = "1. Новая задача\\n2. Список задач\\n3. Выход"



README.md

text



\# Трекер задач

Учебный проект для практики Git.



.gitignore

text



\_\_pycache\_\_/

\*.pyc



Создание репозитория и первый коммит

text



$ git init -b main

Initialized empty Git repository



$ git config user.name "Project222243"

$ git config user.email "student@example.com"



$ git add main.py forms.py README.md .gitignore

$ git commit -m "Create project files"

\[main (root-commit) 33d16d8] Create project files



Первый коммит: 33d16d8 Create project files

Ветка feature/new-ui

text



$ git switch -c feature/new-ui

Switched to a new branch 'feature/new-ui'



В forms.py поменял приветствие:

python



GREETING = "Привет! Это трекер задач"



text



$ git add forms.py

$ git commit -m "Change greeting for new UI"

\[feature/new-ui 6493208] Change greeting for new UI



Изменение в main



Вернулся в main:

text



$ git switch main

Switched to branch 'main'



В forms.py поменял приветствие по-другому:

python



GREETING = "Добро пожаловать в трекер задач v2"



text



$ git add forms.py

$ git commit -m "Add version to greeting"

\[main 82b8bdf] Add version to greeting



Слияние и конфликт

text



$ git merge feature/new-ui

Auto-merging forms.py

CONFLICT (content): Merge conflict in forms.py

Automatic merge failed; fix conflicts and then commit the result.



В forms.py появились маркеры:

text



<<<<<<< HEAD

GREETING = "Добро пожаловать в трекер задач v2"

=======

GREETING = "Привет! Это трекер задач"

>>>>>>> feature/new-ui



Разрешение конфликта



Открыл forms.py, убрал маркеры и оставил один вариант:

python



GREETING = "Привет! Это трекер задач v2"



Проверил, что маркеров не осталось. Затем:

text



$ git add forms.py

$ git commit -m "Resolve conflict in forms.py"

\[main d202f7d] Resolve conflict in forms.py



Merge-коммит: d202f7d Resolve conflict in forms.py

Тег

text



$ git tag v1.0



Тег v1.0 стоит на коммите d202f7d.

История и состояние

text



$ git log --oneline --decorate --all

d202f7d (HEAD -> main, tag: v1.0) Resolve conflict in forms.py

6493208 (feature/new-ui) Change greeting for new UI

82b8bdf Add version to greeting

33d16d8 Create project files



$ git branch -a

&#x20; feature/new-ui

\* main



$ git tag

v1.0



$ git status

On branch main

nothing to commit, working tree clean



Проверка программы после слияния

text



$ python main.py

Привет! Это трекер задач v2

1\. Новая задача

2\. Список задач

3\. Выход



Приветствие обновлённое, меню на месте, маркеров конфликта в файле нет.

Вывод



Что такое ветка. Ветка это отдельная линия разработки. В main лежит стабильная версия, в feature делаешь эксперименты. Если что-то пошло не так, main не пострадал. Потом изменения можно слить обратно.



Как разрешить конфликт. Git видит, что две ветки поменяли одну строку, и не знает, какой вариант оставить. Он ставит маркеры и просит решить вручную. Я открыл файл, выбрал нужный вариант, удалил маркеры, сделал git add и git commit. После этого конфликт считается разрешённым.



Зачем нужен тег. Тег это метка на коммите. Удобно, чтобы обозначить версию или важную точку. Потом можно быстро вернуться к этой точке или сравнить с другой версией. Тег v1.0 у меня стоит на коммите, где конфликт уже разрешён и программа работает.



Что такое fast-forward merge. Это слияние без создания отдельного merge коммита, когда Git просто передвигает указатель main на конец ветки. У меня так не получилось, потому что я менял forms.py и в main тоже, поэтому вышел обычный merge-коммит с двумя родителями.



Зачем смотреть git log. Он показывает историю: кто, когда и что коммитил. Удобно проверять порядок изменений и искать, где что поменялось. Я использовал git log --oneline --decorate --all, чтобы увидеть сразу обе ветки и тег.

