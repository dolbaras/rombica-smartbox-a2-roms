# Changelog

**[Русский](#русский) · [English](#english)**

Полные списки с техническими подробностями / full lists with technical details: [CHANGELOG.ru.txt](https://github.com/dolbaras/rombica-smartbox-a2-port/blob/main/release/CHANGELOG.ru.txt) · [CHANGELOG.txt](https://github.com/dolbaras/rombica-smartbox-a2-port/blob/main/release/CHANGELOG.txt)

---

## Русский

### v1.4 — 2026-12-17 — Android 9 (ATV и AOSP), вторая ревизия платы
**ADB с подтверждением.** В SlimBOX `ro.adb.secure=0`: любой в той же сети получал root-оболочку на порту 5555. Теперь при первом подключении каждого компьютера на экране появляется окно «Отладка по USB» с отпечатком ключа (проверено на приставке: новый ключ — `unauthorized`, после «OK» — `device`). После подтверждения adb остаётся root, как в SlimBOX. Без экрана ключ можно положить в `/data/misc/adb/adb_keys`.

**Вторая ревизия платы — VPM0822** (шасси старше: Amlogic S905X, родная прошивка FW_Smart_Box_A2_221031, плата p212, Mali-450 MP3). Отдельные образы `rombica_a2_vpm0822_android9_*` и загрузчик собраны по родной прошивке этой ревизии: её BL2/BL30, дерево устройств из SlimBOX p212 с данными родной прошивки, то же ядро, U-Boot и Android. **На железе не проверены** (у автора такой приставки нет). Неизвестно: модуль Wi-Fi этой ревизии, Bluetooth, объём ОЗУ; частота CPU — родная, до 1,2 ГГц.

**RustDesk 1.5.5 с аппаратным декодированием** (отдельный APK `rustdesk-1.5.5-a2hw-armeabi-v7a.apk`, 2026-12-18). Новая версия официального клиента (1.5.5 от 08.12.2026) с нашими правками: аппаратный декодер Amlogic выводит кадр прямо в текстуру Flutter. Встаёт поверх нашей сборки 1.4.9 командой `adb install -r`: пакет и подпись те же, versionCode выше, ID, пароль и адресная книга сохраняются (проверено на приставке: контрольные суммы всех файлов данных до и после совпали, список ПК на месте). Сеанс с аппаратным декодированием на 1.5.5 проверен автором на приставке: работает.

**Сборка и инструменты**
- `build.sh` и генератор дерева устройств выбирают ревизию по родной прошивке, которую им дали. У образов VPN0123 ядро, загрузчик и дерево устройств побайтно те же, что в v1.3; в разделах system, vendor и product те же файлы, меняются `ro.adb.secure`, описание сборки и текст CHANGELOG в vendor.
- `tools/flash_delta_adb.py`: обновление Android на работающей приставке по сети (сравнивает system/vendor/product/odm блоками по 1 МиБ, пишет только отличающиеся, проверяет чтением с диска).

**Обновление:** полной установкой. С v1.3 на VPN0123 можно и по сети через `flash_delta_adb.py` (так обновлена приставка автора).

### v1.3 — 2026-10-08 — Android 9 (ATV и AOSP)
**Мониторы ПК.** Монитор 1280×1024 через переходник HDMI-VGA показывал «вход не поддерживается»: Android выбирал 1080p, а режимы VESA ядро настраивало с неверной частотой. Теперь:
- загрузчик выводит режим, который поддерживает подключённый монитор или ТВ (по EDID), в том числе VESA: логотип виден и на мониторе, меню загрузки не растягивается;
- ядро выбирает режимы по пределу частоты монитора, таблицы режимов VESA исправлены по стандарту DMT;
- systemcontrol ставит родной режим монитора, hwcomposer делает интерфейс его размера с той же величиной элементов, что на 1080p; положение изображения хранится для каждого режима;
- в «Разрешении экрана» есть режимы монитора (640×480 … 2560×1440); «Автоматический выбор наилучшего разрешения» больше не закрывает «Настройки»;
- цвет на мониторе — RGB, без смены формата при запуске Android; курсор мыши больше не стоит в углу.

**Система**
- Графика заявлена как OpenGL ES 2.0 — всё, что умеет Mali-450. SlimBOX заявлял 3.2, и приложения для OpenGL ES 3 ставились из Play, но не работали.
- «Оптимизация приложений» Amlogic выключена: она 20 раз в секунду опрашивала процессы (около 4% ядра постоянно) и отключала тепловую защиту, пока на экране бенчмарк или Netflix. Тепловая защита теперь работает всегда.
- Приложение автозапуска SlimBOX больше не падает при каждой загрузке.
- Без скриптов и служб, которые поправляли систему после запуска: клавиатура «как на ПК», правая кнопка мыши, индикатор и скрытие «Подключенных устройств» сделаны в самих компонентах.
- Свойства устройства записаны в те файлы, где их задаёт SlimBOX; журнал ядра снова печатает имена функций.

**Обновление:** только полной установкой (новые загрузчик, ядро, vendor, system и product).

### v1.2 — 2026-10-01 — Android 9 (ATV и AOSP), Armbian на microSD
- Две сборки из одного порта: SlimBOX 9.20 ATV и SlimBOX 9.20 AOSP.
- **Процессор до 1,512 ГГц** (было 1,2): в таблицу частот прошивки сопроцессора (BL30) добавлена эталонная ступень Amlogic для этой платы, 1512 МГц при 1140 мВ. 7-Zip +17%; 10–15 минут полной нагрузки без ошибок, 71 °C с радиаторами.
- Android больше не зависает на логотипе после перезагрузки из Armbian или recovery (eMMC error -110).
- Курсор мыши не «смазывается» и не остаётся текстовым после ухода с поля ввода.
- «Режим удалённого рабочего стола» для RustDesk и RuDesktop: правая кнопка — правый клик, Win, Alt+Tab, PrintScreen уходят на удалённый компьютер.
- В «Расширенных настройках» скрыты вылетавшие экраны Bluetooth (его на плате нет).
- Загрузчик: меню «Android | Armbian» при вставленной карте с Armbian, выбор пультом; без карты грузится Android.
- Версия и список изменений на приставке: Настройки → Проект slimBOXtv → «Порт Rombica SmartBox A2».
- **Armbian 26.11** (Debian 12, ядро 6.18.51) на microSD: server и desktop (Xfce, Thorium с аппаратным H.264, `yt-play`), HDMI, Wi-Fi, звук, пульт и режим мыши, индикатор, zram.

### v1.1 — 2026-09-30 — Android 9
- Wi-Fi: выключение и включение в настройках работает (раньше Wi-Fi пропадал до перезагрузки, иногда зависали настройки).
- Пульт: режим мыши, кнопка «мышь» (стрелки — курсор, OK — нажатие).

### v1.0 — 2026-09-30 — Android 9
- Первая версия: загрузчик (U-Boot из исходников Amlogic с поддержкой S905L2) и ядро 4.9 собраны из исходников, Android — SlimBOX 9.20 ATV.
- Работают HDMI и CVBS, аппаратное видео, звук с точной частотой, Wi-Fi AP6181, microSD в high speed, пульт, двухцветный индикатор (Настройки → «Индикатор»).

---

## English

### v1.4 — 2026-12-17 — Android 9 (ATV and AOSP), a second board revision
**ADB with confirmation.** SlimBOX ships `ro.adb.secure=0`: anyone in the same network got a root shell on port 5555. Now the first connection of each computer shows the "USB debugging" dialog with the key fingerprint (tested on a box: a new key is `unauthorized`, after OK it is `device`). After the confirmation adb is still root, as in SlimBOX. Without a screen the key can be put into `/data/misc/adb/adb_keys`.

**A second board revision, VPM0822** (older chassis: Amlogic S905X, stock firmware FW_Smart_Box_A2_221031, board p212, Mali-450 MP3). Separate images `rombica_a2_vpm0822_android9_*` and a bootloader, built from that revision's stock firmware: its BL2/BL30, the device tree from SlimBOX p212 with the stock firmware's data, the same kernel, U-Boot and Android. **Not tested on hardware** (the author has no such box). Not known: the Wi-Fi module of that revision, Bluetooth, the RAM size; the CPU stays at the stock table, up to 1.2 GHz.

**RustDesk 1.5.5 with hardware decoding** (a separate APK, `rustdesk-1.5.5-a2hw-armeabi-v7a.apk`, 2026-12-18). The new official client (1.5.5 of 2026-12-08) with our changes: the Amlogic hardware decoder renders straight into a Flutter texture. It installs over our 1.4.9 build with `adb install -r`: same package and signature, a higher versionCode, and the ID, password and address book are kept (tested on a box: the checksums of all data files before and after match, the list of PCs is there). A session with hardware decoding on 1.5.5 was tested by the author on a box: it works.

**Build and tools**
- `build.sh` and the device tree generator pick the revision from the stock firmware they are given. For VPN0123 the kernel, bootloader and device tree are byte-identical to v1.3; system, vendor and product hold the same files, only `ro.adb.secure`, the build description and the CHANGELOG text in vendor change.
- `tools/flash_delta_adb.py`: update Android on a running box over the network (compares system/vendor/product/odm in 1 MiB blocks, writes only the changed ones, verifies by reading back from the disk).

**Update:** by a full install. From v1.3 on a VPN0123 it can also be done over the network with `flash_delta_adb.py` (this is how the author's box was updated).

### v1.3 — 2026-10-08 — Android 9 (ATV and AOSP)
**PC monitors.** A 1280×1024 monitor behind an HDMI-VGA adapter showed "input not supported": Android picked 1080p and the kernel set up VESA modes with a wrong clock. Now:
- the bootloader outputs a mode the connected monitor or TV supports (from its EDID), VESA modes included: the boot logo shows on monitors and the boot menu is not stretched;
- the kernel filters modes by the monitor's clock limit, and the VESA mode tables follow the DMT standard;
- systemcontrol sets the monitor's native mode, hwcomposer makes the UI that size with elements the size they have on 1080p; the picture position is kept per mode;
- Screen resolution offers the monitor's modes (640×480 … 2560×1440); "Best resolution" no longer closes Settings;
- monitors get RGB colour with no format change when Android starts; the mouse pointer no longer sticks in the corner.

**System**
- The GPU is declared as OpenGL ES 2.0, all a Mali-450 can do. SlimBOX declared 3.2, so apps that need OpenGL ES 3 installed from Play and then failed.
- Amlogic "app optimization" is off: it polled the processes 20 times a second (about 4% of a core all the time) and switched thermal protection off while a benchmark or Netflix was in front. Thermal protection now always works.
- SlimBOX's Autostart app no longer crashes at every boot.
- No scripts or services that corrected the system after it started: the PC-like keyboard, the right mouse button, the LED and hiding "Connected devices" are done in the components themselves.
- Device properties are set in the files where SlimBOX defines them; the kernel log prints function names again.

**Update:** a full install only (new bootloader, kernel, vendor, system and product).

### v1.2 — 2026-10-01 — Android 9 (ATV and AOSP), Armbian on microSD
- Two builds from the same port: SlimBOX 9.20 ATV and SlimBOX 9.20 AOSP.
- **CPU up to 1.512 GHz** (was 1.2): the SCP firmware (BL30) frequency table gets Amlogic's reference step for this board, 1512 MHz at 1140 mV. 7-Zip +17%; 10–15 minutes of full load without errors, 71 °C with heatsinks.
- Android no longer hangs on the logo after a reboot from Armbian or recovery (eMMC error -110).
- The mouse pointer no longer smears and no longer stays a text cursor after leaving a text field.
- "Remote desktop mode" for RustDesk and RuDesktop: the right button is a right click; Win, Alt+Tab, PrintScreen go to the remote computer.
- Advanced settings: the crashing Bluetooth screens are hidden (the board has no Bluetooth).
- Bootloader: an "Android | Armbian" menu when an Armbian card is inserted, chosen with the remote; without a card Android boots.
- Version and changes on the box: Settings → slimBOXtv project → "Rombica SmartBox A2 port".
- **Armbian 26.11** (Debian 12, kernel 6.18.51) on microSD: server and desktop (Xfce, Thorium with hardware H.264, `yt-play`), HDMI, Wi-Fi, audio, remote and mouse mode, LED, zram.

### v1.1 — 2026-09-30 — Android 9
- Wi-Fi: switching it off and on in Settings works (it used to stay dead until a reboot, Settings sometimes hung).
- Remote: mouse mode on the "mouse" key (arrows move the pointer, OK clicks).

### v1.0 — 2026-09-30 — Android 9
- First version: the bootloader (U-Boot from Amlogic sources with S905L2 support) and the 4.9 kernel built from source; Android is SlimBOX 9.20 ATV.
- Working: HDMI and CVBS, hardware video, audio at the exact rate, AP6181 Wi-Fi, microSD in high speed, the remote, the bi-colour LED (Settings → Indicator).
