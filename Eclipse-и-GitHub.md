Существует два основных варианта работы с GitHub через Eclipse:
 
1. Клонирование существующего проекта с GitHub.
2. Подключение собственного проекта к GitHub.

Для всего этого нужно добавить к Eclipse плагин EGit.
Делается это через _Help->Install New Software_...
В поле _Work with_ пишем _git_ и выбираем из выпадающего списка _http://download.eclipse.org/egit/github/updates-2.3_.
Галочками выделяем   _Collaboration_ и _Eclipse EGit Mylyn GitHub_. Устанавливаем.

### Настройка Eclipse IDE для доступа к репозиторию GitHub
* [Настройка Eclipse IDE для доступа к репозиторию GitHub по протоколу HTTP](http://agentlab.ru/confluence/pages/viewpage.action?pageId=41058472)

* [Настройка Eclipse IDE для доступа к Git-репозиторию по протоколу SSH](http://agentlab.ru/confluence/pages/viewpage.action?pageId=41058453)
Протокол SSH выглядит надёжнее, но лучше разобрать оба случая, они простые.

Как только репозиторий скачан с ним уже можно работать с помощью ПКМ - создавать и управлять ветвями и т.п.

### Добавление имеющегося проекта Eclipse к GitHub
Для этого достаточно выделить проект _ПКМ->Team->Share Project_, выбрать _Git_ и следовать инструкциям Мастера. 
Подробнее в [EGit/User Guide](http://wiki.eclipse.org/EGit/User_Guide#Basic_Tutorial:_Adding_a_project_to_version_control)

Вся работа с Git осуществляется через окно **Git Repositories**. Основные функции вызываются через ПКМ, интуитивно понятно, всё как с клиентами GitHub.