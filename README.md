✦ Nova Launcher
Game & Desktop Hub for Windows 11 · Python + PySide6

English · Русский

English
Nova Launcher is a game launcher and small system dashboard for Windows 11. It collects your games in one library with cover cards, shows how much space and memory is in use, and offers a few maintenance tools in a frameless glass-style window.

The application interface is currently in Russian only.

Features
Game library with cover cards, search and favorites.
Automatic game detection: all Steam libraries, Epic Games, C:\XboxGames, ~/Games and your own folders. You can also add any .exe manually.
Quick launch for games, Steam and Discord, with a local launch history.
System panel: CPU, RAM, disks, temporary files and Recycle Bin size.
Tools: preview and delete the current user's temporary files, trim process working sets to free RAM.
File manager: browse, create, rename, delete and open files.
Customization: six themes, custom accent color, adjustable transparency and background blur.
System tray support.
Installation
Download NovaLauncher_Setup.exe from the Releases page and run it. Python is bundled with the installer. You can choose the installation folder and create desktop and Start menu shortcuts.

The installer is not code-signed, so Windows SmartScreen may show a warning.

Run from source
Requires Python 3.12 x64 (added to PATH).

run.bat
The script creates a virtual environment, installs the dependencies and starts the app. To build the installer, see installer/СБОРКА.txt (in Russian, NSIS is required).

Good to know
Games outside Steam and Epic may need to be added manually.
Steam covers are downloaded from the Steam CDN and cached locally.
Freeing RAM has a temporary effect: Windows can load the data back at any time.
Cleanup only touches the current user's TEMP folder.
The file manager deletes files permanently, bypassing the Recycle Bin.
FPS monitoring is not implemented yet.
Settings, library and history are stored in %APPDATA%\NovaLauncher.
Русский
Nova Launcher — игровой лаунчер и небольшая панель управления для Windows 11. Он собирает игры в одну библиотеку с карточками-обложками, показывает занятое место и память и даёт несколько инструментов обслуживания в безрамочном окне со стеклянным оформлением.

Возможности
Библиотека игр с обложками, поиском и избранным.
Автопоиск игр: все библиотеки Steam, Epic Games, C:\XboxGames, ~/Games и ваши папки. Любой .exe можно добавить вручную.
Быстрый запуск игр, Steam и Discord, локальная история запусков.
Панель системы: процессор, ОЗУ, диски, размер временных файлов и корзины.
Инструменты: просмотр и удаление временных файлов текущего пользователя, освобождение ОЗУ через сжатие рабочих наборов процессов.
Файловый менеджер: навигация, создание, переименование, удаление и открытие файлов.
Оформление: шесть тем, свой цвет акцента, настройка прозрачности и размытия фона.
Работа из системного трея.
Установка
Скачайте NovaLauncher_Setup.exe со страницы Releases и запустите. Python уже входит в установщик. Можно выбрать папку установки и создать ярлыки на рабочем столе и в меню «Пуск».

Установщик не подписан цифровой подписью, поэтому Windows SmartScreen может показать предупреждение.

Запуск из исходников
Нужен Python 3.12 x64 (добавленный в PATH).

run.bat
Скрипт создаст виртуальное окружение, установит зависимости и запустит приложение. Сборка установщика описана в installer/СБОРКА.txt (нужен NSIS).

Важно знать
Игры не из Steam и Epic, возможно, придётся добавить вручную.
Обложки Steam загружаются из Steam CDN и кэшируются локально.
Освобождение ОЗУ даёт временный эффект: Windows может снова загрузить данные.
Очистка затрагивает только папку TEMP текущего пользователя.
Файловый менеджер удаляет файлы безвозвратно, минуя корзину.
Мониторинг FPS пока не реализован.
Настройки, библиотека и история хранятся в %APPDATA%\NovaLauncher.


Make w Claude, GPT, Gemini
Создано с помощью Claude, GPT, Gemini
