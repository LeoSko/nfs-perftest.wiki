## Цель

Разработать методику [адаптивной] настройки параметров протокола NFS для конкретной нагрузки с целью обеспечения максимальной производительности (время отклика/задержка)

## Задачи

  * определить список параметров для настройки NFS (все ли они управляемы в runtime?)
  * определить паттерны доступа
  * автоматизировать запуск тестов для выбранных патернов, и сбор характеристик. 

## Допущения

  * связь хорошая

## Полезные ссылки

* [Тестирующая утилита iozone](http://www.iozone.org/)
* [Mounting NFS File Systems](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/3/html/System_Administration_Guide/s1-nfs-mount.html)
* [Про настройку NFS по-русски](http://help.ubuntu.ru/wiki/nfs)
* [Man по nfs](http://manpages.ubuntu.com/manpages/hardy/man5/nfs.5.html)
* [Общие сведения по монтированию разделов в Linux](http://help.ubuntu.ru/wiki/%D0%BC%D0%BE%D0%BD%D1%82%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5_%D1%80%D0%B0%D0%B7%D0%B4%D0%B5%D0%BB%D0%BE%D0%B2)
* [Сведения о параметре security в NFS](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/6/html/Storage_Administration_Guide/s1-nfs-security.html) 