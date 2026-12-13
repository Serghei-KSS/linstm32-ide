<p align="center">
  <img src="logo.jpg" alt="LinSTM32 IDE" width="320">
</p>

# LinSTM32 IDE

<details open>
<summary><b>Русский</b></summary>

LinSTM32 IDE - среда разработки для микроконтроллеров STM32, которая работает под Linux. В ней пишут код, собирают прошивку, прошивают плату через ST-Link, отлаживают программу и смотрят, что происходит в работающем микроконтроллере.

Программа написана на C с GTK3 и GtkSourceView 3. Отдельная IDE от ST (STM32CubeIDE) не нужна. От ST нужны только архивы STM32Cube для нужных серий.

### Что умеет

**Проекты**
- Создание проекта: имя, микроконтроллер, CMSIS или HAL, тактирование и светодиод.
- Несколько проектов в дереве, сборка, пересборка, очистка, удаление.
- Режимы Debug и Release. Debug собирается с отладочной информацией, Release с оптимизацией.
- Настройки проекта: оптимизация, предупреждения, макросы, пути include, скрипт линкера, newlib-nano, printf с float.
- Новый модуль одной командой: создаются пара `.c` и `.h`, `#include` добавляется в `main.h`.
- Версии проекта: сохранение после удачной сборки, откат проекта или отдельного файла, комментарии к версиям. Git не нужен.

**Редактор**
- Вкладки, деление окна на панели, полноэкранный режим.
- Подсветка синтаксиса, автодополнение и ошибки при наборе.
- С clangd: подсказки полей структур, например после `GPIOC->`, ошибки по ходу набора и переход к определению.
- Переход к определению по F12 или Ctrl+щелчок.

**Микроконтроллеры и компилятор**
- Компилятор Arm GNU Toolchain ставится из программы в домашнюю папку, root не нужен.
- Добавление МК из архива STM32Cube: программа находит описания и библиотеки.

**Отладка**
- Отладка через gdb и ST-Link: точки останова, шаги, продолжение, пауза.
- Вкладки с переменными, наблюдением за выражениями, стеком вызовов, регистрами ядра и консолью gdb.
- Поддержка OpenOCD и J-Link через свою команду запуска сервера.

**Работа с платой без отладчика**
- Программатор: проверка МК, прошивка `.bin` и `.hex`, чтение Flash в файл, стирание, сброс.
- Просмотр и правка памяти МК в HEX.
- Живые значения: переменные и регистры работающего МК обновляются несколько раз в секунду, без остановки.
- Справочник регистров периферии из CMSIS.
- Расход Flash и RAM по секциям.
- Терминал COM-порта: текст или HEX, отправка строк и байтов, линии DTR и RTS.
- Калькулятор с конвертером HEX, DEC и BIN.

### Установка

Установщик `.deb` есть в разделе **Releases**. Текущая версия: 0.0.6 beta.

```
sudo apt install ./linstm32_0.0.6-beta_amd64.deb
linstm32
```

Пакет сам ставит правило udev для ST-Link. Для терминала COM-порта добавь себя в группу `dialout` и перезайди в систему:

```
sudo usermod -aG dialout $USER
```

Все данные по МК, компилятор и журналы лежат в `~/LinSTM32`.

### Статус

Версия бета. Отладка на плате ещё не проверена полностью, а шаблон с тактированием создаётся только для STM32F1.

### Исходный код

Исходники пока не опубликованы. Публикация запланирована после проверки рабочей версии.

### Лицензия

Лицензии пока нет. Все права защищены, автор: Serghei.K.

</details>

<details>
<summary><b>English</b></summary>

LinSTM32 IDE is a development environment for STM32 microcontrollers that runs on Linux. You write code, build firmware, flash the board through ST-Link, debug the program, and watch what the microcontroller is doing while it runs.

The program is written in C with GTK3 and GtkSourceView 3. You do not need STM32CubeIDE. From ST you only need the STM32Cube archives for the families you use.

### Features

**Projects**
- Create a project: name, microcontroller, CMSIS or HAL, clock setup, and LED.
- Several projects in a tree view, with build, rebuild, clean, and delete.
- Debug and Release modes. Debug builds with debug information, Release with optimization.
- Project settings: optimization, warnings, macros, include paths, linker script, newlib-nano, printf with float.
- New module in one step: a `.c` and `.h` pair is created, and `#include` is added to `main.h`.
- Project versions: a snapshot after each successful build, rollback of the project or a single file, comments on versions. Git is not needed.

**Editor**
- Tabs, split panels, full-screen mode.
- Syntax highlighting, autocompletion, and errors while you type.
- With clangd: suggestions for struct fields, for example after `GPIOC->`, errors as you type, and jump to definition.
- Jump to definition with F12 or Ctrl+click.

**Microcontrollers and compiler**
- The Arm GNU Toolchain installs from the program into your home folder. No root needed.
- Add an MCU from an STM32Cube archive: the program finds device descriptions and libraries.

**Debugging**
- Debugging through gdb and ST-Link: breakpoints, stepping, continue, pause.
- Panels for locals, watch expressions, call stack, core registers, and the gdb console.
- OpenOCD and J-Link are supported through a custom server command.

**Working with the board without a debugger**
- Programmer: check the MCU, flash `.bin` and `.hex`, read Flash to a file, erase, reset.
- View and edit MCU memory as HEX.
- Live values: variables and registers of a running MCU update several times a second, without halting it.
- Peripheral register reference from CMSIS.
- Flash and RAM usage by section.
- COM port terminal: text or HEX, sending strings and bytes, DTR and RTS lines.
- Calculator with a HEX, DEC, and BIN converter.

### Installation

The `.deb` installer is in **Releases**. Current version: 0.0.6 beta.

```
sudo apt install ./linstm32_0.0.6-beta_amd64.deb
linstm32
```

The package installs the udev rule for ST-Link. For the COM port terminal, add yourself to the `dialout` group and log out and back in:

```
sudo usermod -aG dialout $USER
```

MCU data, the compiler, and logs are stored in `~/LinSTM32`.

### Status

Beta. Debugging on real hardware is not fully verified yet, and the clock and LED template is generated only for STM32F1.

### Source code

The source code is not published yet. Publication is planned after the working version is verified.

### License

No license yet. All rights reserved. Author: Serghei.K.

</details>
