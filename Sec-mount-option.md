## Описание проблемы
   The NFSv3 client does not support
AUTH_NONE as a valid authentication flavor.  In this case, the server
is returning AUTH_NONE as the only valid authentication flavor.  Since
the client does not support it, an error is generated.
## Полезные ссылки
   * [Возможное решение проблемы с помощью фикса](https://rhn.redhat.com/errata/RHSA-2007-0235.html)