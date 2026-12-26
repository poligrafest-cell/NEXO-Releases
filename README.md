# NEXO

**Русский** · [English](#english)

**NEXO — персональный ИИ-ассистент для Windows 11 и Android.** Чаты и проекты, документы и вложения (DOCX, PDF, XLSX, изображения), голосовой ввод, подключение к облачным и локальным моделям, режим «Компьютер» — ассистент может смотреть на экран и выполнять действия по вашей задаче.

> В этом репозитории публикуются **готовые сборки**. Исходный код приватный.

## Скачать

| Платформа | Файл |
| --- | --- |
| Windows 11, x64 | [NEXO-Setup.exe](https://github.com/poligrafest-cell/NEXO-Releases/releases/latest/download/NEXO-Setup.exe) |
| Android 12 и новее | [NEXO.apk](https://github.com/poligrafest-cell/NEXO-Releases/releases/latest/download/NEXO.apk) |
| Контрольные суммы SHA-256 | [SHA256SUMS.txt](https://github.com/poligrafest-cell/NEXO-Releases/releases/latest/download/SHA256SUMS.txt) |

Все версии и описания — на странице [Releases](https://github.com/poligrafest-cell/NEXO-Releases/releases).

## Как это устроено

- **Windows-приложение** — полноценное окно с треем и автозапуском; чаты, документы и ключи хранятся на вашем компьютере в `%USERPROFILE%\.nexo`.
- **Android-приложение** подключается к серверу NEXO: либо к вашему компьютеру (в одной сети), либо к вашему **облачному серверу** NEXO (версия 0.4.0 и новее). Адрес и код доступа вводятся один раз.
- Последние чаты на телефоне доступны для чтения и без связи.

## Первый запуск

1. **Windows:** запустите `NEXO-Setup.exe`, затем NEXO. Нужен Microsoft Edge WebView2 Runtime (есть в Windows 11).
2. Откройте «Настройки → Модели» и добавьте подключение к своей модели (облачной или локальной, например Ollama). Для облачных моделей нужны собственные учётные данные провайдера; возможны расходы по его тарифу.
3. **Телефон:** установите APK (разрешите установку из этого источника). Введите адрес сервера и код доступа. Для компьютера они показаны в «Настройки → Общие → Подключить телефон»; для облака — выдаются вашим сервером.
4. **Обновление:** установите новую версию поверх прежней. Встроенной проверки обновлений нет — следите за [Releases](https://github.com/poligrafest-cell/NEXO-Releases/releases).

## Безопасность и приватность

- Установщик Windows не имеет подписи Authenticode, поэтому SmartScreen может показать предупреждение. Сверьте SHA-256: `Get-FileHash .\NEXO-Setup.exe` и сравните с `SHA256SUMS.txt`.
- APK подписан ключом проекта; обновление ставится только поверх сборки с той же подписью.
- В режиме «Компьютер» модель получает снимки экрана и управляет вводом. Включайте его только для нужной задачи. Аварийная остановка — **Ctrl+Alt+Shift+Q**.
- Ключи моделей хранятся в зашифрованном виде; в сборки не входят ни ключи, ни ваши данные.

---

## English

[К русской версии](#nexo)

**NEXO is a personal AI assistant for Windows 11 and Android.** Chats and projects, documents and attachments (DOCX, PDF, XLSX, images), voice input, connections to cloud and local models, and a "Computer" mode where the assistant can look at your screen and carry out a task you describe.

> This repository only hosts **ready-made builds**. The source code is private.

### Download

| Platform | File |
| --- | --- |
| Windows 11, x64 | [NEXO-Setup.exe](https://github.com/poligrafest-cell/NEXO-Releases/releases/latest/download/NEXO-Setup.exe) |
| Android 12 and newer | [NEXO.apk](https://github.com/poligrafest-cell/NEXO-Releases/releases/latest/download/NEXO.apk) |
| SHA-256 checksums | [SHA256SUMS.txt](https://github.com/poligrafest-cell/NEXO-Releases/releases/latest/download/SHA256SUMS.txt) |

All versions and release notes are on the [Releases](https://github.com/poligrafest-cell/NEXO-Releases/releases) page. The app interface is in Russian.

### How it works

- **The Windows app** is a full desktop window with a tray icon and autostart. Chats, documents and keys are stored on your computer in `%USERPROFILE%\.nexo`.
- **The Android app** connects to a NEXO server: either your own computer (same network) or your own **cloud NEXO server** (version 0.4.0 and newer). You enter the address and access code once.
- Recent chats stay readable on the phone without a connection.

### First run

1. **Windows:** run `NEXO-Setup.exe`, then start NEXO. Microsoft Edge WebView2 Runtime is required (included in Windows 11).
2. Open "Settings → Models" and add a connection to your model (cloud or local, for example Ollama). Cloud models need your own provider credentials and may cost money under the provider's pricing.
3. **Phone:** install the APK (allow installation from this source) and enter the server address and access code. For a computer they are shown in "Settings → General → Connect phone"; for a cloud server they are issued by that server.
4. **Updating:** install the new version over the old one. There is no built-in update check, so watch [Releases](https://github.com/poligrafest-cell/NEXO-Releases/releases).

### Security and privacy

- The Windows installer is not Authenticode-signed, so SmartScreen may show a warning. Verify SHA-256: run `Get-FileHash .\NEXO-Setup.exe` and compare with `SHA256SUMS.txt`.
- The APK is signed with the project key; an update installs only over a build signed with the same key.
- In "Computer" mode the model receives screenshots and controls input. Enable it only for the task at hand. Emergency stop: **Ctrl+Alt+Shift+Q**.
- Model keys are stored encrypted; builds contain neither keys nor your data.
