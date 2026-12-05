## Що це

Збірка **WSJT-Z** з інтеграцією [uahamaward.com](https://uahamaward.com). Усе інше — оригінальний WSJT-Z від SQ9FVE, без змін.

Це **не офіційний реліз WSJT-Z**. Про проблеми саме з тим, що описано нижче, пишіть сюди, а не авторам WSJT-Z чи WSJT-X.

## Що змінилось від `uaham4`

**Windows: знову працює HTTPS** — вікно PSK Reporter і пошук у QRZ. Інсталятор `uaham4` віз бібліотеки OpenSSL не тієї версії, яку шукає його Qt, тож кожен запит через HTTPS закінчувався помилкою «TLS initialization failed», і вікно PSK Reporter лишалося порожнім. Тепер інсталятор кладе той OpenSSL, з яким зібрано Qt. Якщо у вас `uaham4` під Windows — оновіться. Збірок для Linux це не стосується.

Вада давніша за `uaham4`: і в `uaham1`–`uaham3` HTTPS працював лише там, де OpenSSL 3 випадково знаходився в `PATH`, наприклад поряд зі встановленим WSJT-X.

## Що змінилось від `uaham3`

**WSJT-Z оновлено з 2.0.18 до 2.0.21** — це все, що SQ9FVE випустив відтоді (2.0.19, 2.0.20 і 2.0.21). Фільтр країн, з'єднання з сайтом і український інтерфейс працюють так само, як раніше.

**Нове:**

- **Карта DX-станцій** (Вигляд → Карта DX-станцій) — окреме вікно з мапою світу: на ній видно станції, що кличуть вас, і ваші записані зв'язки.
- **Автоприйом (AutoRx)** — у цикл Auto CQ / Auto Call можна вставити кілька періодів лише прийому. Поки вони тривають, ціль DX очищено, а передавач вимкнено.
- **Архівування журналу** (Файл → Архівувати wsjtx_log.adi) — поточний ADIF-журнал зберігається окремим файлом із датою й часом у назві, а записи далі йдуть у новий.

**Виправлено:**

- **PSK Reporter знову працює.** Сервіс, до якого звертався WSJT-Z, з кінця жовтня не відповідає, тож у `uaham3` вікно PSK Reporter лишалося порожнім. Тепер WSJT-Z користується чинним API pskreporter.info. Вікно оновлюється раз на 5 хвилин і не опитує сервер, коли закрите.
- **TCI** — зникла хибна помилка «frequency is OOB» одразу після підключення трансивера.
- **Запуск** — інтерфейс більше не зависає на 16–20 секунд.
- **Кнопка «Очистити»** — правий клік і потрійний клік тепер роблять одне й те саме. У режимі FT8 Hound після очищення вибирається Tx1, а не Tx6.
- **«Полювання» (Pounce)** вимикається саме, коли ви вмикаєте Auto Call чи Auto CQ.
- **MSK144** — період T/R запам'ятовується окремо для КХ, 6/4 м і 2 м; Ftol за замовчуванням — 100 Гц.

Оновлено бази: `cty.dat`, `ALLCALL7.TXT`, `USState.db`.

Подробиці — у [журналі змін WSJT-Z](https://github.com/sq9fve/wsjt-z/blob/master/changelog.txt).

## Що додано

**Фільтр країн (Налаштування → UaHam Filter).** Обирайте країни зі списку DXCC у двох режимах: *ховати обрані* або *показувати лише обрані*. Прихована станція не з'являється ні у вікні активності діапазону, ні у вікні частоти прийому, ні в переліку активних станцій — і автопослідовність не відповість їй навіть на прямий виклик. `ALL.TXT` зберігає всі декоди, а програми, що читають WSJT-Z по UDP (JTAlert, GridTracker), бачать усе, доки ви самі не увімкнете фільтрування UDP.

На відміну від наявних фільтрів, які шукають збіг тексту в повідомленні, цей питає `cty.dat` — тому «лише Японія» працює для всіх префіксів JA, JE–JS, 7J–7N, 8J–8N разом, включно зі складеними позивними.

**Пряме з'єднання з сайтом (Налаштування → UaHam Site).** WSJT-Z сам віддає кожен записаний зв'язок сторінкам нагород на uahamaward.com — байдуже, записали ви його вручну чи це зробила автопослідовність. **Окрема програма-місток більше не потрібна:** нічого не треба завантажувати й нічого оновлювати. Якщо жодну сторінку журналу не відкрито, нічого не надсилається, і запис зв'язку працює точно так, як завжди.

**Український інтерфейс (Налаштування → Language).** Перекладено головне вікно, меню, налаштування, запис QSO та вікна помилок. Назви режимів, діапазонів, одиниці та ефірні скорочення лишилися англійською навмисно. Мова діє з наступного запуску.

**Вкладка «UaHam» у головному вікні** показує режим фільтра, скільки декодів приховано, чи підключений браузер і скільки QSO надіслано. Те саме коротко — в рядку стану.

## Виправлено в успадкованому коді

Прапорець фільтрації скидався один раз на пачку декодів замість кожного декоду. Через це варто було відфільтрувати один сигнал у періоді — і зникали всі наступні в тій самій пачці, разом з автовідповіддю.

## Встановлення

Windows — `.exe`. Linux — `.deb` або `.rpm` під вашу архітектуру.

---

# English

## What this is

A build of **WSJT-Z** with [uahamaward.com](https://uahamaward.com) integration. Everything else is SQ9FVE's WSJT-Z, unchanged.

This is **not an official WSJT-Z release**. Report problems with what is described below here, not to the WSJT-Z or WSJT-X authors.

## Changed since `uaham4`

**Windows: HTTPS works again** — the PSK Reporter window and QRZ lookups. The `uaham4` installer shipped OpenSSL libraries of a different version than the one its Qt looks for, so every HTTPS request ended in "TLS initialization failed" and the PSK Reporter window stayed empty. The installer now ships the OpenSSL Qt was built with. If you are on `uaham4` under Windows, update. The Linux builds are not affected.

The flaw is older than `uaham4`: in `uaham1`–`uaham3` HTTPS only worked where OpenSSL 3 happened to be on `PATH`, for instance next to an installed WSJT-X.

## Changed since `uaham3`

**WSJT-Z updated from 2.0.18 to 2.0.21** — everything SQ9FVE has released since (2.0.19, 2.0.20 and 2.0.21). The country filter, the site connection and the Ukrainian interface work exactly as before.

**New:**

- **DX Station Map** (View → DX Station Map) — a separate window with a world map showing the stations calling you and the contacts you have logged.
- **AutoRx** — a few receive-only periods can be inserted into the Auto CQ / Auto Call cycle. While they run, the DX target is cleared and the transmitter is disabled.
- **Log rotation** (File → Rotate wsjtx_log.adi) — the current ADIF log is set aside as a file whose name carries the date and time, and logging continues in a fresh one.

**Fixed:**

- **PSK Reporter works again.** The service WSJT-Z queried has not answered since late October, so in `uaham3` the PSK Reporter window stayed empty. WSJT-Z now uses pskreporter.info's current API. The window refreshes every 5 minutes and does not poll the server while it is closed.
- **TCI** — no more spurious "frequency is OOB" error right after the rig is opened.
- **Startup** — the interface no longer freezes for 16–20 seconds.
- **Erase button** — right-click and triple-click now do the same thing. In FT8 Hound mode erasing selects Tx1 instead of Tx6.
- **Pounce** switches itself off when you enable Auto Call or Auto CQ.
- **MSK144** — the T/R period is remembered separately for HF, 6/4 m and 2 m; Ftol defaults to 100 Hz.

Updated data: `cty.dat`, `ALLCALL7.TXT`, `USState.db`.

Details in the [WSJT-Z changelog](https://github.com/sq9fve/wsjt-z/blob/master/changelog.txt).

## What was added

**Country filter (Settings → UaHam Filter).** Pick DXCC entities from a list, in two modes: *hide the chosen ones* or *show only those*. A hidden station appears in neither Band Activity, nor Rx Frequency, nor Active Stations — and auto-sequencing will not answer it even when it calls you directly. `ALL.TXT` keeps every decode, and programs reading WSJT-Z over UDP (JTAlert, GridTracker) see everything, unless you switch on UDP filtering yourself.

Unlike the existing filters, which look for text inside the message, this one asks `cty.dat` — so "Japan only" covers JA, JE–JS, 7J–7N and 8J–8N together, compound callsigns included.

**Direct connection to the site (Settings → UaHam Site).** WSJT-Z hands every logged contact to the award pages on uahamaward.com itself, whether you logged it by hand or auto-sequencing did. **The separate bridge program is no longer needed:** nothing to download, nothing to keep updated. With no log page open nothing is sent, and logging works exactly as it always did.

**Ukrainian interface (Settings → Language).** The main window, menus, settings, the QSO logging dialog and error windows are translated. Mode names, band names, units and on-air abbreviations are deliberately left in English. The language takes effect on the next start.

**A "UaHam" tab in the main window** shows the filter mode, how many decodes were hidden, whether a browser is connected and how many QSOs were sent. The same in short in the status bar.

## Fixed in inherited code

The filtering flag was cleared once per batch of decodes instead of once per decode. One filtered signal in a period was therefore enough to hide every later decode in the same batch, and to suppress auto-sequencing with them.

## Installing

Windows — `.exe`. Linux — `.deb` or `.rpm` for your architecture.
