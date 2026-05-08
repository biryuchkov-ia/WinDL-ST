# 🪟 Microsoft Download Helpers (RG-Adguard)

---

## 🇷🇺 Русская версия

Данный репозиторий содержит описание и быстрые ссылки на полезные веб-инструменты от проекта **RG-Adguard**, которые позволяют получать доступ к оригинальным файлам Microsoft напрямую с серверов компании.

### 🌐 Обзор сервисов

| Сервис | Описание | Основные возможности |
|---|---|---|
| **[files.rg-adguard.net](https://files.rg-adguard.net/)** | База данных образов Microsoft | Поиск хеш-сумм (SHA-1), версий MSDN, поиск ISO по названию. |
| **[store.rg-adguard.net](https://store.rg-adguard.net/)** | Генератор ссылок MS Store | Загрузка .appxbundle, .msixbundle напрямую с серверов MS. |

### 🚀 Как использовать

1. **Поиск оригинальных образов (Files):** Помогает проверить подлинность вашего ISO или найти конкретную версию Windows/Office. Выберите категорию, версию и язык для получения данных о файле.
2. **Загрузка из Store:** Вставьте ссылку на приложение из Microsoft Store, выберите тип ветки (обычно `Retail`) и скачайте нужный установочный файл.

### 🛡️ Безопасность: Проверяйте загруженные файлы
Чтобы убедиться, что вы скачали оригинальный файл без изменений, всегда проверяйте его хеш-сумму (SHA-256 или SHA-1).

**Как проверить в Windows (PowerShell):**
1. Откройте PowerShell.
2. Введите команду: `Get-FileHash путь_к_файлу.iso -Algorithm SHA256`
3. Сравните полученную строку с хешем, указанным на официальном ресурсе.

### ⚠️ Отказ от ответственности: Внешние ссылки и лицензирование

* **Внешние ресурсы:** Данный репозиторий содержит ссылки на сторонние веб-сайты. Автор не контролирует их содержимое и не несет ответственности за их точность или безопасность.
* **Лицензирование:** Программное обеспечение, загруженное по внешним ссылкам, может требовать наличия действующей официальной лицензии. Данный проект не предоставляет ключи активации, «кряки» или любые другие незаконные способы обхода защиты.
* **Использование на свой страх и риск:** Доступ к этим сайтам и установка любого программного обеспечения осуществляются исключительно на ваше усмотрение. Автор не несет ответственности за любые проблемы, возникшие в результате их использования.
* **Удаление:** Если вы являетесь правообладателем и хотите, чтобы ссылка на ваш ресурс была удалена, пожалуйста, создайте «Issue».

---

**Только для ознакомительных целей.**

---

## 🇺🇸 English Version

This repository provides descriptions and quick links for the **RG-Adguard** web tools, which allow you to access original Microsoft files directly from official servers.

### 🌐 Services Overview

| Service | Description | Key Features |
|---|---|---|
| **[files.rg-adguard.net](https://files.rg-adguard.net/)** | Microsoft Image Database | SHA-1 hash verification, MSDN versions info, ISO search by name. |
| **[store.rg-adguard.net](https://store.rg-adguard.net/)** | MS Store Link Generator | Download .appxbundle, .msixbundle files directly, bypassing the Store app. |

### 🚀 How to Use

1. **Finding Original Images (Files):** Useful for verifying ISO authenticity or finding specific Windows/Office builds. Select category, version, and language to get file details and hashes.
2. **Store Downloads:** Paste a Microsoft Store app link into the search field, select the ring (usually `Retail`), and download the required installer file (e.g., `.msix`).

### 🛡️ Security Note: Verify Your Downloads
To ensure you have downloaded an original, unmodified file, always check its hash sum (SHA-256 or SHA-1). 

**How to check on Windows (PowerShell):**
1. Open PowerShell.
2. Run the command: `Get-FileHash path_to_your_file.iso -Algorithm SHA256`
3. Compare the result with the hash provided on the official source.

### ⚠️ External Links & Licensing Disclaimer

* **External Resources:** This repository contains links to third-party websites. The author has no control over their content and is not responsible for their accuracy or safety.
* **Licensing:** Software downloaded via external links may require a valid official license. This project does not provide any activation tools, keys, or illegal workarounds.
* **Use at your own risk:** Accessing these sites and installing any software is done at your own discretion. The author is not liable for any issues arising from their use.
* **Removal:** If you are a copyright holder and wish to have a link removed, please open an Issue.

---

**For informational purposes only.**

---
