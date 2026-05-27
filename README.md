# MailXLSXDownloader

Проект загрузчика вложений Mail.ru:
- 3 аккаунта
- загрузка только XLSX
- сохранение по месяцам
- EXCEL / DBF
- удаление первой строки
- таймер 1 раз в день
- аварийная обработка поврежденных XLSX

Для сборки:
```bat
pip install -r requirements.txt
pyinstaller --onefile --noconsole --name MailXLSXDownloader MailXLSXDownloader.py
```
