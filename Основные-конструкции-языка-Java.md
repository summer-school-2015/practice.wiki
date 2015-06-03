## Основные темы

* Типы данных в Java
* Классы, объекты, методы
* О памяти, конструкторы, деструкторы (finalize)
* Исключения
* Примитивный Ввод-вывод

## Материалы для изучения

* Основы языка https://docs.oracle.com/javase/tutorial/java/nutsandbolts/index.html
* Объектно-ориентированнный взгляд https://docs.oracle.com/javase/tutorial/java/concepts/index.html
* Создание объектов https://docs.oracle.com/javase/tutorial/java/javaOO/objectcreation.html
* Исключения https://docs.oracle.com/javase/tutorial/essential/exceptions/index.html
* Консольный ввод/вывод: https://docs.oracle.com/javase/tutorial/essential/io/cl.html
* Файловый ввод/вывод: https://docs.oracle.com/javase/tutorial/essential/io/file.html 
* Работа со строками: https://docs.oracle.com/javase/tutorial/java/data/strings.html 

## Задание
* Cоздание программы подсчета строк, слов и символов. 

### Описание

Программа, в зависимости от аргументов командной строки читает указанный файл (или ввод из консоли), подсчитывает в данном файле количество строк, слов и символов. И выводит результат на консоль или в виде 2 чисел: СТРОК СЛОВ СИМВОЛОВ

#### Требования

* Если аргументы командной строки не указаны -- ввод и вывод производится с консоли.
* Если укзан аргумент if=filename, то ввод осуществляется из файла filename
* Если укзан аргумент of=filename, то вывод осуществляется в файл filename
* Сборка проекта выполняется в counter.jar
* Запуск java -jar args
* Исходные коды необходимо закомитить в подпапку 1-counter


