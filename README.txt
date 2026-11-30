Траты PRO 1.3 — PWA пакет

Состав: index.html, manifest.webmanifest, sw.js и значки 192/512.

Установка: разместите ВСЕ файлы на HTTPS-хостинге (например, GitHub Pages), откройте HTTPS-адрес. На iPhone: Safari → Поделиться → На экран «Домой». На компьютере/Android — команда установки в браузере.

Google Drive: в Google Cloud включите Google Drive API, создайте OAuth Client ID типа Web application, добавьте точный HTTPS-origin приложения в Authorized JavaScript origins, настройте OAuth consent screen (при Testing добавьте свой аккаунт в Test users). В приложении откройте «Ещё» → «Резервные копии и Google Drive», вставьте Client ID и подключите Drive. Используется scope drive.appdata и закрытая папка appDataFolder. Client ID не секрет; токен хранится только в памяти вкладки.

Важно: PWA и Google Drive не работают при открытии через file://. Нужен HTTPS. Синхронизация выполняется вручную по кнопке, а не в фоне. Основные данные также остаются в localStorage устройства; продолжайте делать резервные копии.
