# Контур DJ · Kontur DJ

**[Скачать для Mac · Download for Mac — DMG 0.10.1](https://github.com/kostan2000-blip/kontur-dj-releases/releases/download/v0.10.1/Kontur-DJ-0.10.1-macOS-arm64.dmg)** &nbsp; · &nbsp; [Русский](#русский) &nbsp; · &nbsp; [English](#english) &nbsp; · &nbsp; [История · Releases](https://github.com/kostan2000-blip/kontur-dj-releases/releases)

**Apple silicon · macOS 14+ · Тестовая версия / Test build · Интерфейс на русском / Russian UI**

Соберите сет из своей музыки и послушайте, как треки звучат вместе, ещё до выхода за пульт.  
Plan a DJ set from your own tracks and hear each transition before you step up to the decks.

![Демонстрационный часовой сет с двумя деками, графиком энергии и точками входа и выхода / One-hour demo set with two decks, an energy curve and mix points](docs/set-0.10.1.png)

## Русский

### Руководство внутри приложения

Откройте **Справка → Открыть руководство**. В девятистраничном PDF на русском есть восемь снимков экрана, от первого импорта до экспорта сета. **Справка → Сохранить PDF как…** сохраняет отдельную копию в выбранной папке. Обе команды работают без интернета. При обновлении программы вы получаете руководство для её версии.

### Первый сет

1. **Подготовка.** Перетащите папку или несколько треков MP3, WAV или AIFF. Начните с «Только анализ». Проверьте BPM, тональность, код Camelot, энергию, подсказки по жанру и метки.
2. **Библиотека.** Щёлкните по цветной волне, чтобы сразу услышать нужное место. Потяните край столбца «Волна», чтобы увеличить дорожку. Повторное нажатие на кнопку воспроизведения ставит трек на паузу и продолжает с того же места.
3. **Сет.** Попробуйте «Автоподбор» или перетащите треки вручную. Сравните тональности соседних треков и форму сета от входа до выдоха. Смените способ сведения у одного перехода, у выделенных или у всех. Доступны вплетение, луп на входе, луп на выходе и смена в долю.
4. **Прослушивание.** Стрелки ← и → перемещают на 4, 8, 16 или 32 такта. Shift со стрелкой ведёт к соседнему переходу с запасом в четыре такта. «Экспорт» сохраняет WAV, XML для rekordbox и M3U8. Папка Engine Library для Denon пока тестовая. На PRIME GO она ещё не проверена.

### Установка и первое открытие

1. [Скачайте DMG](https://github.com/kostan2000-blip/kontur-dj-releases/releases/download/v0.10.1/Kontur-DJ-0.10.1-macOS-arm64.dmg). Закройте прежнюю версию, откройте образ, перенесите **«Контур DJ»** в **«Программы»** и запустите оттуда. Если у вас 0.9.0 или старше, выполните этот переход вручную один раз.
2. Сборка подписана локально, без нотариального заверения Apple. Если macOS не может проверить разработчика, закройте предупреждение. Убедитесь, что скачали файл из этого выпуска. Для проверенной копии откройте ** → Системные настройки → Конфиденциальность и безопасность**. Прокрутите вниз и нажмите **«Все равно открыть»** рядом с «Контур DJ». Подтвердите действие и нажмите **«Открыть»**.
3. Кнопка доступна примерно час после попытки запуска. При предупреждении о вредоносном ПО или повреждении файла остановитесь. [Инструкция Apple](https://support.apple.com/ru-ru/guide/mac-help/mh40616/mac).
4. В **«Контур DJ» → «Настройки…»** (⌘,) включите **«Автоматически обновлять»** или используйте «Проверить обновления…». Вход в GitHub не нужен. Перед перезапуском программа дождётся остановки звука и сохранения правок. Канал включает тестовые выпуски.

**Ваши файлы.** Анализ выполняется на Mac. Перед переименованием проверьте результат в «Новых копиях». Режим «В своей папке» может менять оригиналы после каждого импорта и нарушить ссылки в других библиотеках. Сначала сохраните резервную копию. Для совета ИИ можно вручную перенести текст плана в свой чат через браузер. Вход в подписку внутри приложения пока не реализован.

Только для личного некоммерческого тестирования. [Сообщить об ошибке](https://github.com/kostan2000-blip/kontur-dj-releases/issues/new). Укажите версию macOS, формат трека, действия и ожидаемый результат. Обсуждение публичное. Уберите имена, пути и данные аккаунтов, не прикладывайте музыку.

## English

### Built-in guide

Choose **Справка → Открыть руководство** (Help → Open Guide). The nine-page Russian PDF contains eight screenshots covering import, set planning and export. Choose **Справка → Сохранить PDF как…** (Help → Save PDF As) to keep a separate copy. Both commands work offline. Each update includes its matching guide.

### Try your first set

1. **Prepare (Подготовка).** Drop in a folder or a selection of MP3, WAV or AIFF tracks. Start in analysis-only mode (Только анализ). Review BPM, musical key, Camelot code, energy, genre suggestions and cue points.
2. **Library (Библиотека).** Click a colored waveform to play from that position. Drag the edge of the waveform column to see more detail. Press the same play button to pause or resume.
3. **Set (Сет).** Use auto selection (Автоподбор) or drag tracks into place. Check the keys of both neighbors and shape the energy curve. Choose a long blend, an incoming loop, an outgoing loop or a cut on the beat. Apply your choice to one transition, a selection or the whole set.
4. **Listen.** Use ← or → to jump 4, 8, 16 or 32 bars. Shift plus an arrow takes you four bars before the adjacent transition. Export (Экспорт) supports WAV, rekordbox XML and M3U8. The experimental Denon Engine Library export has yet to be tested on a PRIME GO.

### Install and open

1. [Download the DMG](https://github.com/kostan2000-blip/kontur-dj-releases/releases/download/v0.10.1/Kontur-DJ-0.10.1-macOS-arm64.dmg). Quit any older version. Open the disk image, drag **Контур DJ** to **Applications** and launch it from there. Users on 0.9.0 or earlier need this one manual upgrade.
2. This build is locally signed and has not been notarized by Apple. If macOS cannot verify the developer, dismiss the alert. Confirm that your copy came from this release. For a copy you trust, open ** → System Settings → Privacy & Security**, scroll down and click **Open Anyway** next to Контур DJ. Authenticate if prompted and click **Open**.
3. The button appears for about an hour after a launch attempt. Stop if macOS reports malware or file damage. [Apple guide](https://support.apple.com/en-us/guide/mac-help/mh40616/mac).
4. Choose **Контур DJ → Настройки…** (⌘,) and enable **Автоматически обновлять** for automatic updates. Choose **Проверить обновления…** to check manually. No GitHub sign-in is required. The app waits for playback to stop and edits to be saved before restarting. This channel includes test builds.

**Your files.** Analysis runs on your Mac. Preview renaming on new copies (Новые копии) first. In-place mode (В своей папке) can modify originals on each import and break links in other libraries. Back up your files first. The optional AI workflow lets you take a text plan to your own browser chat manually. There is no in-app subscription sign-in yet.

For personal, non-commercial testing only. [Report an issue](https://github.com/kostan2000-blip/kontur-dj-releases/issues/new). Include the macOS version, audio format, steps and expected result. Issues are public. Omit personal details, file paths, account information and music files.

---

[0.10.1 · SHA-256 · Что нового / Release notes](https://github.com/kostan2000-blip/kontur-dj-releases/releases/tag/v0.10.1) · [FFmpeg 7.1.6](https://ffmpeg.org/releases/ffmpeg-7.1.6.tar.xz) (LGPL 2.1+) · [TagLib](https://taglib.org/) (MPL 1.1)

В этом репозитории находятся установщики и документация. Для установки выберите DMG. Лицензии и материалы сторонних компонентов находятся внутри приложения.  
This repository hosts installers and documentation. Choose the DMG to install. Third-party notices and applicable source packages are included in the app.
