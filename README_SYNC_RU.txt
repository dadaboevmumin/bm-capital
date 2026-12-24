BM CAPITAL — восстановление синхронизации

Файлы в архиве:
- index.html — заменить основной index.html в корне GitHub-репозитория.
- service-worker.js, manifest.webmanifest, папка icons — обновить в корне репозитория; cache version увеличена.
- Code.gs — полный код для Google Apps Script (вставляется в редактор Apps Script, не в GitHub).

Порядок установки:
1. Сначала сделайте копию Google Sheets. На сайте нажмите Export backup и сохраните JSON-файл.
2. В Apps Script замените весь Code.gs содержимым Code.gs из архива, сохраните.
3. Deploy > Manage deployments > Edit > New version > Deploy. Сохраните существующий URL Web App.
4. В GitHub замените index.html, service-worker.js, manifest.webmanifest и папку icons файлами из архива. Все должны лежать в корне репозитория; не загружайте папку архива целиком как вложенную папку.
5. Commit changes, дождитесь GitHub Pages, затем откройте сайт с Ctrl+F5.
6. Проверьте, что статус стал Connected/Synced. Сначала убедитесь, что в Google Sheets остались прежние данные.

Новая синхронизация передаёт аккаунты и сделки небольшими JSONP-пакетами во временный скрытый лист, проверяет количество записей и только затем обновляет основные листы. Если передача не завершится, существующие листы Accounts/Trades/Trade Quality не должны быть заменены частичными данными.

Важно: API-ключ ранее был виден на скриншотах. После проверки работы замените его одновременно в CONFIG.API_KEY в Apps Script и CLOUD.key в index.html.
