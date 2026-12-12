CHRISTMAS TICKET — файли сайту та серверної частини

У ZIP є:
- index.html — публічна сторінка, адреса QR-коду
- scanner.html — мобільний сканер
- display.html — екран ноутбука
- config.js — адреса Apps Script backend
- Code.gs — серверний код для Google Apps Script

ВАЖЛИВО:
1. Репозиторій GitHub публічний. НЕ записуйте секретні ключі у файли HTML або config.js.
2. У Code.gs вставте власні SCANNER_KEY і DISPLAY_KEY, які ви вже придумали.
3. QR_URL у Code.gs уже встановлений на:
   https://maksimenkotimoha-dot.github.io/christmas-ticket/
4. У config.js вставте URL розгорнутого Google Apps Script Web App, що закінчується на /exec.
5. Після заміни Code.gs у Apps Script оновіть існуюче розгортання на нову версію, не створюючи нове.
6. У GitHub Pages завантажте index.html, scanner.html, display.html та config.js у корінь гілки main.

Посилання:
Гість:
https://maksimenkotimoha-dot.github.io/christmas-ticket/

Сканер:
https://maksimenkotimoha-dot.github.io/christmas-ticket/scanner.html?key=ВАШ_SCANNER_KEY

Дисплей:
https://maksimenkotimoha-dot.github.io/christmas-ticket/display.html?key=ВАШ_DISPLAY_KEY

Ключі в URL — це секрети доступу. Не публікуйте ці посилання у відкритому доступі.
