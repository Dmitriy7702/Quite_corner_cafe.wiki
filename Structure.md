# ENG:
**The project structure is represented by the standard architecture of flask applications**

* The main code is placed in the WebApp application class, which is located in the corresponding file. The program is just starting from the main file
* All html forms are located in the templates folder
* Images (errors, standard and icons) are located in the static/img folder, in the corresponding directories
* CSS styles are located in the same static/css folder.
* The database files are located in the data directory
* All work with the api has been moved to the api folder. The rest api parsers are located here in the test subdirectory.
* The files that are most important for the project are located at the root of the project.

# RUS:
**Структура проекта представлена стандартной архитектурой flask-приложений**

* Основной код вынесен в класс приложения WebApp, который находится в соответствующем файле. Из файла main программа только запускается
* Все html-формы находятся в папке templates
* Изображения (ошибок, стандартные и иконок) находятся в папке static/img, в соответствующих директориях
* В этой же папке static/css расположены css-стили
* Файлы работы с БД находятся в каталоге data
* Вся работа с api вынесена в папку api. Здесь в подкаталоге rest расположена работа с rest-api парсеры
* В корне проекта расположены важнейшие для работы проекта файлы