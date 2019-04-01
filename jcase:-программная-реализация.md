## Описание алгоритма

Основная функция визуализации имеет в качестве входного параметра строку (ссылку на json файл) и работает по следующему алгоритму:

* Если входная строка пустая, отобразить ошибку
* Попытаться загрузить файл по ссылке, в случае неудачи отобразить ошибку
* Попытаться десериализовать файл в json объект, в случае неудачи отобразить ошибку
* Если json объект не содержит всех необходимых полей, отобразить ошибку
* Отрисовать блок A0
* Отрисовать Uml Usecase

## Диаграмма деятельности

[UML Activity](https://github.com/stankin/oop-app/blob/master/files/uml-activity.txt)<br>
![none](http://www.plantuml.com/plantuml/proxy?idx=0&src=https://raw.githubusercontent.com/stankin/oop-app/master/files/uml-activity.txt)<br>
