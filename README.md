# TrguiNG — русская версия

**Графический интерфейс для удалённого управления демоном Transmission**

![Последний релиз](https://img.shields.io/github/v/release/Alevpi/TrguiNG-RU)
![Загрузки](https://img.shields.io/github/downloads/Alevpi/TrguiNG-RU/total)
![Проверка кода](https://img.shields.io/github/actions/workflow/status/Alevpi/TrguiNG-RU/lint.yml?label=Lint&event=push)

![Логотип TrguiNG](https://i.imgur.com/QdgMWwW.png)

**TrguiNG-RU** — неофициальная русифицированная версия [TrguiNG](https://github.com/OpenScopeProject/TrguiNG), приложения для удалённого управления торрент-клиентом [Transmission](https://transmissionbt.com/).

В этой версии переведён на русский язык пользовательский интерфейс. Основа приложения и его функциональность сохранены. Оригинальный проект является переписанной версией [transgui](https://github.com/transmission-remote-gui/transgui) и использует [Tauri](https://tauri.app/).

Интерфейс разработан на TypeScript с использованием [React](https://react.dev/) и библиотеки [Mantine](https://mantine.dev/). Серверная часть написана на [Rust](https://www.rust-lang.org/).

Приложение можно использовать двумя способами:

- **Как настольную программу** для Windows, Linux и macOS.
- **Как веб-интерфейс Transmission** — для этого нужно указать путь к веб-файлам TrguiNG в переменной окружения `TRANSMISSION_WEB_HOME`.

Скриншоты оригинального приложения доступны в [Wiki проекта](https://github.com/OpenScopeProject/TrguiNG/wiki).

## Возможности

- Работа с несколькими серверами одновременно в отдельных вкладках (только в настольной версии).
- Создание торрент-файлов с быстрым многопоточным вычислением хешей (только в настольной версии).
- Гибкая фильтрация торрентов.
- Поддержка современных возможностей Transmission: меток, групп пропускной способности и последовательной загрузки.
- Светлая и тёмная темы оформления.
- Русифицированный пользовательский интерфейс.

Для работы требуется Transmission версии 2.40 или новее.

## Скачать

**[Скачать TrguiNG-RU — последнюю версию](https://github.com/Alevpi/TrguiNG-RU/releases/latest)**

В разделе релизов публикуются готовые установщики для Windows:

- **EXE (NSIS)** — стандартный установщик Windows.
- **MSI** — пакет для Windows Installer.

Исходный код и оригинальный проект: [OpenScopeProject/TrguiNG](https://github.com/OpenScopeProject/TrguiNG).

## Сборка из исходного кода

### Необходимые компоненты

- [Node.js 20](https://nodejs.org/) или новее.
- [Rust 1.92](https://www.rust-lang.org/) или новее.
- База данных GeoIP в формате MMDB, размещённая в каталоге `src-tauri`.

Загрузить базу данных можно командой:

```bash
wget -nv -O src-tauri/dbip.mmdb "https://github.com/openscopeproject/TrguiNG/releases/latest/download/dbip.mmdb"
```

Также актуальная база доступна на сайте [DB-IP](https://db-ip.com/db/download/ip-to-country-lite).

### Сборка приложения

Установите зависимости и запустите сборку:

```bash
npm install
npm run build
```

Оптимизированная веб-сборка будет создана в каталоге `dist`, а исполняемый файл — в `src-tauri/target/release`. Установочные пакеты будут находиться в `src-tauri/target/release/bundle/...`.

Исполняемый файл содержит необходимые ресурсы приложения, за исключением базы данных GeoIP. Его можно использовать как переносимую программу, однако для работы GeoIP рекомендуется установить приложение с помощью установщика.

### Режим разработки

Для запуска режима разработки выполните команды в двух отдельных терминалах:

```bash
npm run webpack-serve
npm run tauri-dev
```

Webpack будет отслеживать изменения в каталоге `src/` и обновлять интерфейс. Tauri будет отслеживать изменения в `src-tauri/` и при необходимости пересобирать и перезапускать приложение.

## Использование TrguiNG как веб-интерфейса Transmission

Transmission поддерживает пользовательские веб-интерфейсы. Чтобы использовать TrguiNG, запустите демон Transmission с переменной окружения `TRANSMISSION_WEB_HOME`, указывающей на каталог с веб-файлами интерфейса. Transmission будет отдавать их через адрес `.../transmission/web/`.

### Пример настройки в Debian

1. Скачайте последний архив `trguing-web-xxxx.zip` со страницы [релизов оригинального проекта](https://github.com/OpenScopeProject/TrguiNG/releases).
2. Распакуйте архив в удобный каталог. Убедитесь, что у пользователя, от имени которого работает Transmission (по умолчанию `debian-transmission`), есть права на чтение файлов.
3. Откройте systemd-файл службы Transmission: `/etc/systemd/system/multi-user.target.wants/transmission-daemon.service`.
4. Добавьте в секцию `[Service]` следующую строку:

   ```ini
   Environment=TRANSMISSION_WEB_HOME=/path/to/extracted/trguing/zip
   ```

5. Перезагрузите конфигурацию systemd и перезапустите службу:

   ```bash
   sudo systemctl daemon-reload
   sudo systemctl restart transmission-daemon
   ```

### AppArmor и SELinux

В системах с AppArmor или SELinux может потребоваться дополнить существующий профиль безопасности `transmission-daemon` или создать новый, чтобы разрешить демону чтение файлов TrguiNG.

Пример для AppArmor в Ubuntu Server. Добавьте в файл `/etc/apparmor.d/local/transmission-daemon`:

```
/path/to/extracted/trguing/zip/ r,
/path/to/extracted/trguing/zip/** r,
```

Затем перезагрузите профиль:

```bash
apparmor_parser -r /etc/apparmor.d/transmission
```

## Лицензия

Оригинальный проект распространяется на условиях **GNU Affero General Public License v3 (AGPL-3.0)**. Подробности приведены в файле `LICENSE.txt`.

TrguiNG-RU — неофициальная русификация оригинального проекта. Права на оригинальный код принадлежат его авторам.
