# Проверка APK в VirusTotal

В этом документе собрана информация о проверке APK-файла Markdown Reader в сервисе VirusTotal.

## Отчёт VirusTotal

- **Сервис:** [VirusTotal](https://www.virustotal.com/)
- **SHA-256 проверенного файла:** `b131daedca0947d0bd1fa033eba03c7070de31a5c2f6bea43ab39c8e881dde26`
- **Отчёт:** [Открыть результаты проверки APK](https://www.virustotal.com/gui/file/b131daedca0947d0bd1fa033eba03c7070de31a5c2f6bea43ab39c8e881dde26/detection)
- **Количество обнаружений антивирусами:** не указано: актуальные показатели отчёта не удалось достоверно прочитать при подготовке этого документа.
- **Дата анализа:** см. дату в отчёте VirusTotal.

> Ссылка указывает на отчёт для конкретного файла по его SHA-256. Она не гарантирует, что любая другая сборка приложения совпадает с проверенным APK.

## Как самостоятельно проверить APK

1. Скачайте APK из [GitHub Releases](../../releases).
2. Вычислите SHA-256 файла. Например, в Windows PowerShell:
   ```powershell
   Get-FileHash -Algorithm SHA256 .\markdown_reader-v1.5.1.apk
   ```
3. Сравните полученное значение с хешем выше. Если хеши не совпадают, результат VirusTotal относится к другому файлу.
4. Откройте [отчёт VirusTotal](https://www.virustotal.com/gui/file/b131daedca0947d0bd1fa033eba03c7070de31a5c2f6bea43ab39c8e881dde26/detection) и проверьте количество обнаружений и дату последнего анализа.
