# Imugi-Panel-RPM-DEB
RPM/DEB packages for the web-based admin panel for the mieru/mita proxy server

+ **Imugi-Panel**: https://github.com/FJCrux/Imugi-Panel
+ **mita** (собственно сервер): https://github.com/enfein/mieru

**Зависимости** (RPM/DEB): [mita](https://github.com/enfein/mieru/releases), systemd

После установки на сервер пакетов `mita` и `imugi-panel` активируйте сервис запуска панели и перезапустите его:
```
systemctl enable imugi-panel; systemctl restart imugi-panel
```
Получаем статус сервиса `imugi-panel` и копируем из него данные для первого входа (вроде этого): 
```
==============================================
 Panel admin created
   username: admin
   password: SpiTL2J5oLe7vdkA
 Change it in Settings after first login.
```
Прокидываем локальный порт панели `8686` с сервера на локальный порт компа, например `2222` через SSH-туннель и подключаемся к панели http://127.0.0.1:2222 через браузер.
```
ssh -p 22022 -L 2222:127.0.0.1:8686 user@IP_вашего_VPS
```
+ **-p 22022** — SSH-порт на сервере
+ **-L 2222:127.0.0.1:8686** — проброс порта `8686` с VPS на локальный порт `2222`

Для удобства и автоматизации подключения можно использовать [MyTunnel](https://github.com/AKotov-dev/MyTunnel).

+ Введите полученные ранее данные `username` / `password` и зайдите в панель управления
+ Настройки - Сервер: здесь вводим "Публичный адрес (для приложений клиентов)", Сохраняем
+ Настройки - Администратор панели: Здесь можно изменить `имя` Администратора и `пароль`
+ Пользователи - Добавить пользователя: Вводим Имя пользователя, Сохраняем
+ В строке пользователя жмём "Подключить" - "Ручной импорт" и копируем ссылку mierus://... в буфер или сканируем QR-код
+ Ссылку из буфера можно вставить в клиент Hiddify, NekoBox, Exclave и т.п.
+ Подключаемся...

