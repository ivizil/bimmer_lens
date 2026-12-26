# BimmerLens

**[English](#english) · [Русский](#русский)**

BMW F-series diagnostics for macOS. Read fault codes, graph live measurements and compare scans over an ENET cable.

Диагностика BMW F-серии на Mac. Читайте ошибки, следите за показаниями на графиках и сравнивайте сканирования через ENET-кабель.

![macOS 14+](https://img.shields.io/badge/macOS-14%2B-007AFF) ![Apple silicon and Intel](https://img.shields.io/badge/Apple%20silicon%20%2B%20Intel-Universal-24292F) ![ENET](https://img.shields.io/badge/BMW%20F--series-ENET-007AFF)

**[⬇ Download the latest DMG · Скачать последнюю версию](../../releases/latest)**

## Screenshots / Скриншоты

[![Live Data — synchronized charts / Live-данные — графики с синхронным курсором](screenshots/live-data.png)](screenshots/live-data.png)

**[Live Data](#live-data-and-recording)** · Move the cursor along one chart to compare engine speed, fuel rail pressure and battery voltage at the same instant.

**[Live-данные](#графики-и-запись-данных)** · Ведите курсор по одному графику, чтобы сравнить обороты двигателя, давление в топливной рампе и напряжение АКБ в один момент времени.

<table>
<tr>
<td width="50%" valign="top">
<a href="screenshots/connection.png"><img src="screenshots/connection.png" alt="Connection — scan in progress / Подключение — сканирование блоков"></a>
<p><b><a href="#connect-to-your-bmw">Connection</a></b> · Check the VIN, series and engine. Here, BimmerLens is scanning unit 13 of 19.</p>
<p><b><a href="#подключение-к-bmw">Подключение</a></b> · Сверьте VIN, серию и двигатель. На снимке идёт опрос 13-го блока из 19.</p>
</td>
<td width="50%" valign="top">
<a href="screenshots/control-units.png"><img src="screenshots/control-units.png" alt="Control Units — fault counts by ECU / Блоки управления — число ошибок в каждом блоке"></a>
<p><b><a href="#scan-and-read-faults">Control Units</a></b> · Orange triangles mark units with faults. Double-click a row to see the codes for that unit.</p>
<p><b><a href="#сканирование-и-ошибки">Блоки управления</a></b> · Оранжевым треугольником отмечены блоки с ошибками. Дважды нажмите на строку, чтобы увидеть их коды.</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="screenshots/fault-codes.png"><img src="screenshots/fault-codes.png" alt="Fault Codes — stored fault E12C1D / Ошибки — сохранённая ошибка E12C1D"></a>
<p><b><a href="#scan-and-read-faults">Fault Codes</a></b> · Select a code to check its status and compare the translated description with the German original.</p>
<p><b><a href="#сканирование-и-ошибки">Ошибки</a></b> · Выберите код, чтобы проверить статус ошибки и сравнить перевод описания с немецким оригиналом.</p>
</td>
<td width="50%" valign="top">
<a href="screenshots/expert-console.png"><img src="screenshots/expert-console.png" alt="Expert Console — traffic log / Консоль эксперта — журнал обмена данными"></a>
<p><b><a href="#expert-console">Expert Console</a></b> · The Traffic tab shows requests and replies with timestamps. Save the log for later analysis.</p>
<p><b><a href="#консоль-эксперта">Консоль эксперта</a></b> · На вкладке «Трафик» видны запросы и ответы с отметками времени. Журнал можно сохранить для анализа.</p>
</td>
</tr>
</table>

## English

[Screenshots](#screenshots--скриншоты) · [Install](#installation) · [Try the simulator](#try-the-simulator) · [Connect](#connect-to-your-bmw) · [Faults](#scan-and-read-faults) · [Live data](#live-data-and-recording) · [Reports](#history-and-reports) · [Troubleshooting](#troubleshooting)

### What you can do

| Sidebar section | What to use it for |
| --- | --- |
| **Connection** | Find the car, check its VIN, connect by IP or start a simulated BMW. |
| **Control Units** | See which electronic control units (ECUs) answered and inspect their addresses, serial numbers and fault counts. |
| **Fault Codes** | Search and filter diagnostic trouble codes (DTCs). Inspect the conditions recorded when a fault occurred. |
| **Live Data** | Plot values over time, compare several charts at one instant and record samples to CSV. |
| **History** | Compare two scans of the same VIN and export a report for your workshop. |
| **Expert Console** | Send diagnostic requests to one ECU, inspect network traffic and check which data identifiers it supports. |

### Requirements and coverage

- **Mac** with Apple silicon or Intel, running macOS 14 Sonoma or later.
- **Car** from the BMW F-series with ENET support. Use an OBD-II to RJ45 ENET cable and, if needed, a USB or Thunderbolt Ethernet adapter. Bluetooth ELM327 adapters are not supported.
- **No car or cable required** for the built-in simulator.

Version **0.1.0** is an early release. Scanning and selected measurements have been tested on a **BMW 418i Gran Coupé (F36, B38)**. ECU coverage, descriptions and available measurements vary by vehicle. Fault clearing has been tested in the simulator and still needs verification on a real car.

### Installation

1. Open [Releases](../../releases/latest). Under **Assets**, download `BimmerLens-0.1.0.dmg` and the matching `.dmg.sha256` file. GitHub's automatic **Source code** archives do not contain the app.
2. Check the download using the command below. Open the DMG and drag **BimmerLens** onto **Applications**. The image includes **Install EN.pdf** and **Установка RU.pdf**. Eject it after copying.
3. Launch BimmerLens from **Applications**. This build is signed locally without Developer ID or Apple notarization. If the app opens, skip to step 5. If macOS cannot verify the developer or the app, dismiss the alert. Only proceed if you trust the download.
4. Open **System Settings → Privacy & Security → Security**. Find BimmerLens, click **Open** if shown, then **Open Anyway** and confirm. The option is available for about an hour after a launch attempt. [Apple's instructions](https://support.apple.com/en-us/guide/mac-help/mh40616/mac)
5. Allow **Local Network** access when prompted. If you previously denied it, enable BimmerLens under **System Settings → Privacy & Security → Local Network** on macOS versions that show this section.

<details>
<summary>Verify the download in Terminal</summary>

If both files are in Downloads, run the following command. Substitute the version you downloaded.

```sh
cd ~/Downloads
shasum -a 256 -c BimmerLens-0.1.0.dmg.sha256
```

Look for `BimmerLens-0.1.0.dmg: OK`. If the checksum differs, or macOS reports damage or malware, stop. Keep Gatekeeper enabled.

</details>

### Try the simulator

1. In **Connection → Simulator**, choose `f36_b38` and click **Start simulator**.
2. Click **Scan all control units** (⌘R). A fresh demo returns **10 control units and 6 faults, 2 active**.
3. Click **Show faults** and search for `CD8487`. Select it to see a stored engine ECU fault with sample freeze-frame data. Descriptions marked **Demo** are fictional.
4. Open **Live Data**, choose **Engine** in the presets menu and click **Start**. Watch engine speed change without a cable.
5. Click **Stop**, then **Connection → Disconnect** before connecting to a car.

The second scenario, `f36_b38_real`, uses anonymized responses from a real F36. Its scan returns 19 ECUs and 18 faults. Live readings in both scenarios are simulated.

### Connect to your BMW

1. Park the vehicle, connect the ENET cable to the OBD-II socket and the Mac, and switch the ignition on. The engine can stay off for a fault scan.
2. In **System Settings → Network**, select the Ethernet adapter. Set **Configure IPv4** to **Using DHCP** under **Details → TCP/IP**. On a direct cable, a self-assigned `169.254.x.x` address is expected. Allow about 30 seconds.
3. In **Connection**, click **Find vehicle** (⇧⌘F). Check the VIN and click **Connect** beside the matching car. If you already know the vehicle gateway's IP address, enter it manually.
4. Under **Series and engine**, enter the actual codes if known, for example `F36` and `B38`. BimmerLens remembers them by VIN and uses them to filter measurements and match fault descriptions.

### Scan and read faults

Click **Scan all control units**. Open **Control Units** and double-click a row to see that ECU's faults. **Show all** removes the ECU filter. A read error or missing response means the ECU's status is unknown.

In **Fault Codes**, search by code, ECU name or description and use the status filter.

| Status | Meaning |
| --- | --- |
| **Active** | The ECU reports the fault as present now. |
| **Stored** | The ECU has a record of an earlier fault. |
| **Pending** | The ECU detected a fault that has yet to be confirmed. |

Select a code while connected to request its **Freeze frame** and **Extended data**. Some ECUs return only raw bytes or no snapshot. A code can be valid even when its description is missing. See [BMW database](#bmw-database).

> **Before clearing faults, export the scan.** In **Control Units**, right-click an ECU and choose **Clear faults…** to erase its entire fault memory. Even when opened from a single fault, this action affects every code in that ECU. **Fault Codes → Clear all** applies to all units with faults in the scan. Both actions require confirmation. An unresolved fault may return immediately.

### Live data and recording

1. Open **Live Data**. Use **Presets** or filter by name or identifier. The menu displays the current preset's name when one is selected.
2. For a first recording, try engine speed, coolant temperature and voltage where available. Choose **5 Hz** and a **60 s** chart window, then click **Start** (⌘L).
3. Enable **Synchronized cursor** and hover over a chart to compare readings at the same time. **Copy values** (⇧⌘C) copies the current, minimum and maximum readings for pasting into a spreadsheet.
4. Choose **Save selection as set…** in the presets menu to reuse the selection under **My sets**.
5. Click **Record**. The parameter selection is locked during recording. Click **Stop recording** and choose a location for the CSV before disconnecting. Use **Stop** (⌘.) to end live polling.

Available rates are 2, 5 and 10 Hz. Chart windows cover 30, 60 or 120 seconds. If the actual rate falls below the requested rate, select fewer parameters. **Export parameter list…** saves the available parameter definitions as JSON. Use **Record** for a time series.

### History and reports

Each completed full scan is saved locally under its VIN. To check a repair, run a second full scan, open **History**, select the newer scan and choose the earlier one under **Compare with**. Expand **New faults**, **Gone** and **Still present**. The comparison always runs from older to newer.

Use **Export** from a scan or saved report. Choose **PDF report…** for a readable summary, **Fault list (CSV)…** for one row per fault, or **Full data (JSON)…** for the structured scan. Right-click a saved scan and choose **Delete…** to remove that report from the Mac.

### BMW database

The optional [bmw-unified-db](https://github.com/gediz/bmw-unified-db) reference adds fault descriptions and measurements for supported ECU variants. BimmerLens can read codes without it. The bundled demo descriptions are only used in the simulator. The optional download is about 130 MB. The imported database takes about 20 MB on disk, depending on the release.

1. Open **Settings → BMW Database → Download…**. For offline installation, choose **Import file…** and select `bmw.sqlite` or `bmw.sqlite.gz` from the database project's releases.
2. Connect to the car and run a full scan to identify ECU variants. Look for **BMW database** in **Live Data**. External data is disabled in simulator mode.
3. For German descriptions, enable **Translate BMW database texts**. Apple's on-device translation requires macOS 26 or later and a supported language pack. Use **Download language…** if prompted. A built-in glossary provides partial translations. Check the original text when accuracy matters.

### Expert Console

Try this in the **simulator** first. In **Requests**, select **DME (0x12)**, choose **Templates → VIN (22 F190)** and click **Send** (⌘Return). The response contains the simulated VIN. **Traffic** shows the exchanged messages. **DID scanner** reads a range of data identifiers and can export the results as JSON.

Leave **Expert mode** off for routine diagnostics. Commands that write data, run routines or reset an ECU can change vehicle behavior or damage a module. They require expert mode and separate confirmation.

### Troubleshooting

| Symptom | What to check |
| --- | --- |
| No vehicle found | Check ignition, cable, Ethernet address and local network access. Retry **Find vehicle**. For manual connection use the car's gateway IP, not the Mac's address. |
| The connection drops | Check **Settings → Connection** for automatic reconnect, retry count and timeouts. Recording can resume after reconnecting, but no samples are collected during the interruption. |
| A parameter disappeared | Check **Series and engine**. Values rejected by the ECU are remembered per VIN. Enable **Show unsupported** in Live Data to see them. |
| A fault has no description | Confirm the profile and optional database. Save the code, ECU name and status even if no text is available. |

### Language, privacy and license

- **Settings → General → Interface language** offers English, Russian, German, French, Spanish and Brazilian Portuguese. Click **Restart Now** to apply a change. **Descriptions language** separately controls fault descriptions, parameter names and reports.
- Scan history, translations and downloaded reference data stay on your Mac. Reports, filenames and traffic logs may contain the VIN or serial numbers. Remove identifying details before sharing.
- To uninstall, finish any recording, disconnect, quit BimmerLens and move the app from Applications to the Trash. Use **History** and **Settings → BMW Database** first if you also want to remove saved scans and the optional database.
- BimmerLens is distributed under the MIT License. See `License.txt` in the DMG. BMW diagnostic data is not bundled and remains subject to its own rights. BimmerLens is an independent project with no affiliation with BMW AG.

[Back to top](#bimmerlens) · [Русская версия ↓](#русский)

---

## Русский

**[⬇ Скачать BimmerLens для macOS](../../releases/latest)**

[Скриншоты](#screenshots--скриншоты) · [Установка](#установка) · [Симулятор](#знакомство-с-симулятором) · [Подключение](#подключение-к-bmw) · [Ошибки](#сканирование-и-ошибки) · [Графики](#графики-и-запись-данных) · [Отчёты](#история-и-отчёты) · [Решение проблем](#решение-проблем)

### Возможности

| Раздел | Что можно сделать |
| --- | --- |
| **Подключение** | Найти автомобиль, проверить VIN, подключиться по IP-адресу или запустить симулятор BMW. |
| **Блоки управления** | Посмотреть, какие электронные блоки ответили, узнать их адреса, серийные номера и количество ошибок. |
| **Ошибки** | Найти код неисправности (DTC), проверить его статус и посмотреть, при каких условиях возникла ошибка. |
| **Live-данные** | Следить за показаниями, сопоставлять графики в один момент времени и записывать измерения в CSV. |
| **История** | Сравнить два сканирования по VIN и подготовить отчёт для сервиса. |
| **Консоль эксперта** | Отправить диагностический запрос конкретному блоку, посмотреть обмен данными и проверить, какие идентификаторы поддерживает блок. |

### Требования и совместимость

- **Mac** с процессором Apple silicon или Intel и macOS 14 Sonoma или новее.
- **BMW F-серии** с поддержкой ENET. Для подключения нужен ENET-кабель с разъёмами OBD-II и RJ45. Если у Mac нет порта Ethernet, подойдёт адаптер USB или Thunderbolt на Ethernet. Bluetooth-адаптеры ELM327 не поддерживаются.
- **Симулятор** работает без автомобиля и кабеля.

Версия **0.1.0** находится на раннем этапе тестирования. Сканирование и часть измерений проверены на **BMW 418i Gran Coupé (F36, B38)**. Список блоков, доступные параметры и описания ошибок зависят от автомобиля. Стирание ошибок проверено на симуляторе. На реальном автомобиле эту функцию ещё предстоит проверить.

### Установка

1. На странице [последнего релиза](../../releases/latest) раскройте **Assets**. Скачайте `BimmerLens-0.1.0.dmg` и соответствующий файл `.dmg.sha256`. Автоматические архивы GitHub **Source code** не содержат готового приложения.
2. Проверьте контрольную сумму по инструкции ниже. Откройте DMG и перетащите **BimmerLens** на папку **Applications** («Программы»). Внутри также лежат памятки **Установка RU.pdf** и **Install EN.pdf**. После копирования извлеките образ.
3. Откройте BimmerLens из «Программ». Сборка подписана локально без Developer ID и не прошла проверку Apple. Если приложение открылось, переходите к шагу 5. Если macOS не может проверить приложение или разработчика, закройте предупреждение. Продолжайте только в том случае, если доверяете источнику.
4. Откройте **Системные настройки → Конфиденциальность и безопасность → Безопасность**. Найдите сообщение о BimmerLens. Если видите кнопку «Открыть», нажмите её. Выберите **«Всё равно открыть»** и подтвердите запуск. Кнопка доступна около часа после попытки открытия. [Инструкция Apple](https://support.apple.com/ru-ru/guide/mac-help/mh40616/mac)
5. Когда macOS запросит доступ к **локальной сети**, разрешите его. Если вы уже отказали, включите BimmerLens в разделе **Системные настройки → Конфиденциальность и безопасность → Локальная сеть**, если он есть в вашей версии macOS.

<details>
<summary>Как проверить контрольную сумму в Терминале</summary>

Если оба файла находятся в «Загрузках», выполните команды ниже. Подставьте номер скачанной версии.

```sh
cd ~/Downloads
shasum -a 256 -c BimmerLens-0.1.0.dmg.sha256
```

Должно появиться сообщение `BimmerLens-0.1.0.dmg: OK`. Если сумма не совпадает или macOS сообщает о повреждении приложения либо вредоносном ПО, не запускайте BimmerLens. Оставьте Gatekeeper включённым.

</details>

### Знакомство с симулятором

1. Откройте **Подключение → Симулятор**, выберите сценарий `f36_b38` и нажмите **Запустить симулятор**.
2. Нажмите **Сканировать все блоки** (⌘R). При первом сканировании этого сценария вы увидите **10 блоков и 6 ошибок, из них 2 активные**.
3. Нажмите **Показать ошибки** и найдите `CD8487`. Выберите эту сохранённую ошибку блока управления двигателем, чтобы посмотреть пример стоп-кадра. Описания с пометкой **Демо** вымышлены.
4. Откройте **Live-данные**, в меню пресетов выберите **Двигатель** и нажмите **Старт**. На графике будут меняться обороты двигателя.
5. Нажмите **Стоп**, затем **Подключение → Отключиться**. Теперь можно подключить настоящий автомобиль.

Второй сценарий, `f36_b38_real`, основан на обезличенной записи ответов реальной F36. В нём сканер находит 19 блоков и 18 ошибок. В обоих сценариях меняющиеся показания генерирует симулятор.

### Подключение к BMW

1. Припаркуйте автомобиль. Подключите ENET-кабель к разъёму OBD-II и к Mac, затем включите зажигание. Для чтения ошибок запускать двигатель необязательно.
2. Откройте **Системные настройки → Сеть**, выберите адаптер Ethernet и откройте **Подробнее → TCP/IP**. Для IPv4 выберите автоматическую настройку по DHCP. При прямом подключении Mac обычно сам назначает себе адрес вида `169.254.x.x`. Это может занять около 30 секунд.
3. Откройте **Подключение** и нажмите **Найти автомобиль** (⇧⌘F). Сверьте VIN и нажмите **Подключиться** рядом с нужной машиной. Если знаете IP-адрес шлюза автомобиля, его можно ввести вручную.
4. В строке **Серия и двигатель** укажите коды своего автомобиля, если они известны. Например, для тестовой машины это `F36` и `B38`. Приложение запоминает их по VIN, чтобы подбирать описания ошибок и отбирать подходящие параметры.

### Сканирование и ошибки

Нажмите **Сканировать все блоки**. Откройте **Блоки управления** и дважды нажмите на строку блока, чтобы увидеть его ошибки. Кнопка **Показать все** снимает фильтр по блоку. Если блок не ответил или произошла ошибка чтения, его состояние остаётся неизвестным.

В разделе **Ошибки** можно искать по коду, названию блока или описанию и отбирать записи по статусу.

| Статус | Что он означает |
| --- | --- |
| **Активна** | По данным блока, неисправность присутствует сейчас. |
| **Сохранена** | Блок сохранил запись о неисправности, возникшей ранее. |
| **Ожидает** | Блок обнаружил неисправность, но ещё не подтвердил её. |

Пока автомобиль подключён, выберите ошибку. Приложение запросит **стоп-кадр** с условиями возникновения ошибки и **дополнительные данные**. Некоторые блоки возвращают только набор байтов или не сохраняют стоп-кадр. Если у кода нет расшифровки, попробуйте подключить [базу BMW](#база-bmw).

> **Перед стиранием сохраните отчёт.** В разделе **Блоки управления** нажмите правой кнопкой на нужный блок и выберите **Стереть ошибки…**. Очищается вся память ошибок блока, даже если вы вызвали эту команду из карточки одного кода. Команда **Ошибки → Стереть все** затрагивает все блоки, в которых сканер нашёл ошибки. Обе команды требуют подтверждения. Если причина не устранена, ошибка может сразу появиться снова.

### Графики и запись данных

1. Откройте **Live-данные**. Выберите **Пресеты** или найдите параметры по названию или идентификатору. Если набор уже выбран, на кнопке меню отображается его название.
2. Для первой записи попробуйте выбрать обороты двигателя, температуру охлаждающей жидкости и напряжение бортсети, если эти параметры доступны. Установите частоту **5 Гц**, окно **60 с** и нажмите **Старт** (⌘L).
3. Включите **Синхронный курсор** и наведите указатель на график. Остальные графики покажут значения в тот же момент. Команда **Копировать значения** (⇧⌘C) копирует текущие, минимальные и максимальные показания для вставки в таблицу.
4. Чтобы использовать выбранные параметры в следующий раз, откройте меню пресетов и нажмите **Сохранить выбранное как набор…**. Набор появится в разделе **Мои наборы**.
5. Нажмите **Запись**. Пока идёт запись, менять набор параметров нельзя. До отключения от автомобиля нажмите **Остановить запись** и сохраните CSV. Чтобы завершить опрос, нажмите **Стоп** (⌘.).

Доступные частоты опроса — 2, 5 и 10 Гц. Окно графика — 30, 60 или 120 секунд. Если фактическая частота ниже заданной, сократите число параметров. Команда **Экспорт списка параметров…** сохраняет в JSON перечень доступных параметров. Для сохранения самих измерений используйте **Запись**.

### История и отчёты

Каждое полное сканирование автоматически сохраняется на Mac и привязывается к VIN. Чтобы проверить результат ремонта, повторно просканируйте автомобиль. В разделе **История** откройте свежий отчёт и в поле **Сравнить с** выберите сканирование до ремонта. Раскройте группы **Новые ошибки**, **Исчезли** и **Остались**. Приложение всегда сравнивает результаты от более раннего к более позднему.

В текущем или сохранённом отчёте откройте **Экспорт**. Выберите **Отчёт PDF…** для сервиса, **Список ошибок (CSV)…** для таблицы с одной строкой на ошибку или **Все данные (JSON)…** для дальнейшей обработки. Чтобы убрать отчёт с Mac, нажмите на него правой кнопкой в истории и выберите **Удалить…**.

### База BMW

Дополнительная база [bmw-unified-db](https://github.com/gediz/bmw-unified-db) содержит описания ошибок и параметры для разных вариантов блоков. Читать коды можно и без неё. Встроенные демонстрационные описания используются только в симуляторе. Размер загрузки зависит от версии базы и составляет около 130 МБ. После импорта база занимает около 20 МБ.

1. Откройте **Настройки → База BMW → Загрузить…**. Если на Mac нет интернета, выберите **Импорт файла…** и укажите `bmw.sqlite` или `bmw.sqlite.gz` из релиза проекта базы данных.
2. Подключитесь к автомобилю и выполните полное сканирование, чтобы определить варианты блоков. В разделе **Live-данные** появятся доступные группы **База BMW**. В симуляторе внешняя база отключена.
3. Для немецких описаний включите **Переводить тексты базы BMW**. Для перевода средствами Apple на самом Mac нужны macOS 26 или новее и поддерживаемый языковой пакет. При необходимости нажмите **Загрузить язык…**. Встроенный глоссарий даёт частичный перевод. Если важна точность, сверьтесь с оригиналом.

### Консоль эксперта

Начните с **симулятора**. На вкладке **Запросы** выберите блок **DME (0x12)**, затем **Шаблоны → VIN (22 F190)** и нажмите **Отправить** (⌘Return). В ответе будет VIN виртуального автомобиля. На вкладке **Трафик** виден обмен сообщениями. **Сканер DID** читает диапазон идентификаторов данных и позволяет сохранить результаты в JSON.

Для обычной диагностики оставьте **Режим эксперта** выключенным. Команды записи, запуска процедур и перезагрузки могут изменить работу автомобиля или повредить блок. Для них требуется режим эксперта и отдельное подтверждение каждого запроса.

### Решение проблем

| Что произошло | Что проверить |
| --- | --- |
| Автомобиль не найден | Проверьте зажигание, кабель, адрес Ethernet и доступ к локальной сети. Повторите поиск. Для ручного подключения нужен IP-адрес шлюза автомобиля, а не адрес Mac. |
| Связь прерывается | Проверьте автоматическое переподключение, число попыток и таймауты в разделе **Настройки → Подключение**. Запись может продолжиться после восстановления связи. Во время разрыва показания не поступают. |
| Параметр пропал из списка | Проверьте поля **Серия и двигатель**. Приложение запоминает неподдерживаемые параметры по VIN. Включите **Показать неподдерживаемые** в разделе Live-данных, чтобы увидеть их. |
| У ошибки нет описания | Проверьте профиль машины и установку дополнительной базы. Сохраните код, название блока и статус ошибки, даже если расшифровки пока нет. |

### Язык, конфиденциальность и лицензия

- В разделе **Настройки → Основные → Язык интерфейса** доступны английский, русский, немецкий, французский, испанский и бразильский португальский. После изменения нажмите **Перезапустить**. Пункт **Язык описаний** отдельно задаёт язык описаний ошибок, названий параметров и отчётов.
- История, переводы и загруженная база хранятся на Mac. В отчётах, названиях файлов и журналах трафика могут встречаться VIN и серийные номера. Перед публикацией удалите идентифицирующие данные.
- Чтобы удалить приложение, завершите запись, отключитесь от автомобиля, закройте BimmerLens и переместите его из «Программ» в Корзину. Если хотите удалить и сохранённые сканирования, и дополнительную базу, предварительно сделайте это в разделах **История** и **Настройки → База BMW**.
- BimmerLens распространяется по лицензии MIT. Текст лицензии находится в файле `License.txt` внутри DMG. Диагностические данные BMW в поставку не входят, права на них сохраняются за правообладателями. BimmerLens — независимый проект, не связанный с BMW AG.

[Наверх](#bimmerlens) · [English ↑](#english)
