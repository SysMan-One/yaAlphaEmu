# yaAlphaEmu - AlphaEmu, эмулятор AlphaServer ES40/GS80 / AlphaServer ES40/GS80 emulator

[![kits](https://github.com/SysMan-One/yaAlphaEmu/actions/workflows/kits.yml/badge.svg)](https://github.com/SysMan-One/yaAlphaEmu/actions/workflows/kits.yml)

*Русский текст - первым, English below.*

## Русский

### Что это

AlphaEmu - системный эмулятор AlphaServer ES40 (процессор Alpha EV6/21264,
чипсет Tsunami) для Linux. На нём работает OpenVMS Alpha V8.3. Консоль
`P00>>>` и PALcode - собственные, прошивка DEC (SRM) не нужна и не
поставляется. Автор: StarLet Squad и Ruslan R. Laishev.

Это репозиторий только с готовыми двоичными файлами; исходных текстов здесь
нет. Freeware для некоммерческого использования; коммерческая лицензия - отдельно (см. "Лицензия").

Пример вывода `--version` (сборка для x86-64):

```
AlphaEmu 1.01.08 (X.01-01ECO08), DEC Alpha EV6 / AlphaServer ES40 emulator
Built for x86-64, guest code translator yes, DEC SRM console not included
53C810 SCSI adapter (tape, scsi.disk*) not included
```

Что моделируется:

* 1-4 процессора (vCPU; у модели GS80 до 8), память гостя до 32 ГБ (`memory.bits` 26..35);
* модель AlphaServer GS80 (Wildfire, `system.model = gs80`): до 8 vCPU в
  двух QBB, память поровну по QBB, RAD в OpenVMS (RAD_SUPPORT 207);
  системный диск - только на ISP1040;
* диски на IDE (`DQA0:`, `DQB0:`) и на SCSI-адаптере QLogic ISP1040
  (`DKA0:`; с `isp.tcq = 1` - очередь команд с тегами и Fast Path DKDRIVER),
  образы - файлы хоста; диски SCSI могут быть и блочными устройствами хоста
  (с 1.01.04, в том числе со сквозной передачей SCSI-команд SG_IO); образ компакт-диска OpenVMS - как IDE-диск;
* адаптер Fibre Channel QLogic ISP2312 (`FGA0:`, диски `$1$DGA`*n*`:`, с 1.01.04;
  с 1.01.07 - два пути к одному диску и отказы порта и канала по расписанию);
* сеть: DE500-BA (до четырёх адаптеров, `EWA0:`-`EWD0:`), Intel 82540EM
  (`EIA0:`, jumbo-кадры), DEGXA-TA (Broadcom 5703); все - на TAP-устройствах
  хоста (у DE500 запись в TAP может идти в своём потоке, `net.tx_thread = 1`);
* последовательная консоль (`OPA0:`) на терминале или TCP/UNIX-сокете;
* контрольные точки (checkpoint) состояния;
* загрузка по сети (MOP) с сервера загрузки OpenVMS или InfoServer;
  кластер VMScluster из нескольких эмуляторов.

### Состав архива выпуска

Для каждой архитектуры - архив `alphaemu-<ver>-<arch>.tar.gz`, его
контрольная сумма `alphaemu-<ver>-<arch>.tar.gz.sha256` и подпись
`alphaemu-<ver>-<arch>.tar.gz.minisig`. Архитектуры:

* `x86_64` - статический двоичный файл, с транслятором гостевого кода (JIT;
  с 1.01.08 - плотная раскладка оттранслированного кода, `jit.dense`:
  компиляция HP C в госте занимает примерно на 18% меньше времени на одном
  vCPU с `jit.link = 1`);
* `aarch64` - статический двоичный файл, с транслятором гостевого кода (JIT,
  с версии 1.00.53).

В архиве:

| Файл | Что это |
|---|---|
| `alphaemu` | эмулятор |
| `samples/alphaemu-native.cfg` | образец файла параметров - начните с него |
| `samples/` | другие образцы (DCL-процедуры, скрипты) |
| `alphaemu_users_guide.pdf` | руководство пользователя: устройства, параметры, консоль, эксплуатация |
| `README.txt` | краткое описание |
| `EULA.txt` | лицензионное соглашение |
| `NOTICES.txt` | компоненты сторонних авторов, товарные знаки |
| `LICENSE-Apache-2.0.txt` | лицензия Apache 2.0 (StarLet и `samples/`) |
| `LICENSE-musl.txt` | лицензия библиотеки musl |
| `SHA256SUMS` | контрольные суммы файлов комплекта |

### Проверка подписи

Значок `kits` вверху - еженедельная проверка в GitHub Actions: для всех выпусков
на x86_64 и aarch64 скачиваются архивы, сверяются `.sha256`, подпись и
`SHA256SUMS` комплекта, запускается `alphaemu --version`.

Архивы подписаны ключом [minisign](https://jedisct1.github.io/minisign/).
Контрольная сумма ловит только порчу при скачивании, а подпись - ещё и
подмену: подделать её без закрытого ключа нельзя. Открытый ключ (он же в
файле `minisign.pub` этого репозитория):

```
RWQl4NAqFsHKkNoHkS52WSZSk+2kb+e58DWYpoi/jVFa6TqOTAm3Ph14
```

Проверка (пакет `minisign` есть в Debian, Ubuntu, Fedora и др.):

```
minisign -Vm alphaemu-<ver>-<arch>.tar.gz -P RWQl4NAqFsHKkNoHkS52WSZSk+2kb+e58DWYpoi/jVFa6TqOTAm3Ph14
```

Должно быть `Signature and comment signature verified`. Если minisign пишет
`Signature verification failed` - архив не тот, что мы выпустили: не
запускайте его и напишите нам. Подписаны все выпуски, начиная с 1.00.45.

### Требования к хосту

* 64-битный Linux: x86-64 с инструкцией CMPXCHG16B или aarch64 (ARMv8),
  JIT есть на обеих;
* память хоста не меньше памяти гостя плюс запас; одно ядро хоста на один vCPU;
* для сети - TAP-устройства (нужны права root); для `mem.lock` и
  `host.rt_prio` - право блокировать память и использовать приоритеты
  реального времени;
* ничего из прошивки DEC.

### Быстрый старт

```
sha256sum -c alphaemu-<ver>-<arch>.tar.gz.sha256
minisign -Vm alphaemu-<ver>-<arch>.tar.gz -P RWQl4NAqFsHKkNoHkS52WSZSk+2kb+e58DWYpoi/jVFa6TqOTAm3Ph14
tar xzf alphaemu-<ver>-<arch>.tar.gz
cd alphaemu-<ver>-<arch>
cp samples/alphaemu-native.cfg /полный/путь/alphaemu.cfg
# отредактируйте его: пути к образам дисков, TAP
./alphaemu /полный/путь/alphaemu.cfg
```

У приглашения `P00>>>`:

```
P00>>> boot dka0
```

Фрагмент образца файла параметров:

```
memory.bits      = 30                       # 1 ГБ
cpu.count        = 2
smp.threads      = 1
isp.disk0        = /srv/alphaemu/vmssys.img # системный диск, DKA0:
# disk.dqa0      = /srv/alphaemu/AXPVMS83.raw  # образ CD, "boot dqa0"
# net.tap        = tap0                     # DE500-BA, EWA0:
console.nvram    = /srv/alphaemu/console.nvram
jit.enable       = 1                        # x86-64 и aarch64
jit.link         = 1
```

### Чего в комплекте нет

Нужны ваши собственные носители OpenVMS Alpha V8.3 и лицензии (PAK) на
OpenVMS и на слойные продукты. Ничего из этого не поставляется.

### Ограничения

* В этот выпуск не входят адаптер SCSI 53C810 (поэтому нет ленты/BACKUP на
  ленту) и консоль DEC SRM.
* Проверена только OpenVMS Alpha V8.3; другие системы не проверялись.
* Нет видеокарты, клавиатуры и мыши, дискеты, USB, ATAPI CD-ROM; DECwindows
  работает на X-сервере хоста.
* Не более четырёх процессоров (у GS80 - восьми); контрольная точка восстанавливается только
  сборкой эмулятора с той же раскладкой контрольной точки (иначе - сообщение `CKPTLAY`), с тем же числом CPU и объёмом памяти и не содержит
  данных дисков.
* aarch64: скорость зависит от процессора хоста; JIT здесь новый (с 1.00.53),
  проверен на 1, 2 и 4 vCPU (Neoverse-N1, Cortex-A72).
* Собственная консоль умеет загрузку, SET/SHOW переменных и список устройств;
  диагностики и обновления прошивки в ней нет.

### Сообщения об ошибках

Через Issues этого репозитория на GitHub
(https://github.com/SysMan-One/yaAlphaEmu/issues). Укажите версию (`--version`),
архитектуру, файл параметров и фрагмент журнала.

### Поддержать проект

Помочь развитию AlphaEmu пожертвованием, тестами или сообщением об ошибке -
см. `SUPPORT.md`.

### Лицензия

Бесплатно для некоммерческого использования (личное и учебное, некоммерческие
исследования, оценка перед покупкой). Для коммерческого использования нужна
отдельная лицензия автора. Условия - в `EULA.txt`, сторонние компоненты - в
`NOTICES.txt`. Исходные тексты не распространяются. Включать AlphaEmu в
коммерческий продукт или услугу можно только с письменного разрешения автора.
Вопросы о лицензии и коммерческая лицензия: zator@yandex.ru.

### Товарные знаки

DEC, Alpha, AlphaServer, OpenVMS и другие названия - товарные знаки их
владельцев; см. `NOTICES.txt`. AlphaEmu не связан с их владельцами.

### Сопутствующие проекты / Companion projects

| Проект | Что это | Состояние | URL |
|---|---|---|---|
| IA64Emu | эмулятор HP Integrity (Itanium 2) для OpenVMS I64 V8.4; узлы AlphaEmu и IA64Emu работают в одном VMScluster | готов, двоичные комплекты | https://github.com/SysMan-One/yaIA64Emu |
| MSCP-Hub | MSCP-сервер дисков на Linux для узлов OpenVMS: диски кластера и загрузка сателлитов AlphaEmu (MOP) | готов, исходники GPL v3 | https://github.com/SysMan-One/MSCP-Hub |
| yaVTERM | шифрованный терминал и передача файлов для OpenVMS | готов | https://gitlab.com/SysMan-One/yavterm |
| yaDCX | сборщик комплектов (kits) для OpenVMS, выпуск X-02-00ECO01 | готов | https://github.com/SysMan-One/yaDCX |
| yaDX | DX, полноэкранный файловый менеджер для OpenVMS; комплекты в выпусках | готов | https://github.com/SysMan-One/yaDX |

---

## English

### What it is

AlphaEmu is a system emulator of the AlphaServer ES40 (Alpha EV6/21264
processor, Tsunami chipset) for Linux. It runs OpenVMS Alpha V8.3. The
`P00>>>` console and the PALcode are its own: no DEC firmware (SRM) is needed
or shipped. By StarLet Squad and Ruslan R. Laishev.

This repository holds binaries only; there are no sources here. The program
is freeware for non-commercial use; commercial licence separately (see "Licence").

Sample `--version` output (x86-64 build):

```
AlphaEmu 1.01.08 (X.01-01ECO08), DEC Alpha EV6 / AlphaServer ES40 emulator
Built for x86-64, guest code translator yes, DEC SRM console not included
53C810 SCSI adapter (tape, scsi.disk*) not included
```

What is modelled:

* 1 to 4 processors (vCPUs; up to 8 on the GS80 model), guest memory up to 32 GB (`memory.bits`
  26..35);
* an AlphaServer GS80 model (Wildfire, `system.model = gs80`): up to 8 vCPUs
  in two QBBs, the memory split over the QBBs, RADs in OpenVMS
  (RAD_SUPPORT 207); the system disk on the ISP1040 only;
* disks on IDE (`DQA0:`, `DQB0:`) and on the QLogic ISP1040 SCSI adapter
  (`DKA0:`; with `isp.tcq = 1` tagged command queuing and DKDRIVER's Fast
  Path); the images are host files; the SCSI disks may also be host block
  devices (since 1.01.04, SCSI pass-through by SG_IO included); the OpenVMS CD image is used as an
  IDE disk;
* a QLogic ISP2312 Fibre Channel adapter (`FGA0:`, disks `$1$DGA`*n*`:`,
  since 1.01.04; since 1.01.07 two paths to one disk and scheduled port and
  link faults);
* network: DE500-BA (up to four adapters, `EWA0:` to `EWD0:`), Intel 82540EM
  (`EIA0:`, jumbo frames), DEGXA-TA (Broadcom 5703); all on host TAP devices
  (the DE500 can write to its TAP in a thread of its own, `net.tx_thread = 1`);
* a serial console (`OPA0:`) on the terminal or on a TCP/UNIX socket;
* checkpoints of the machine state;
* network boot (MOP) from an OpenVMS boot server or an InfoServer; a
  VMScluster of several emulators.

### What is in a release archive

For each architecture there is an archive `alphaemu-<ver>-<arch>.tar.gz`, its
checksum `alphaemu-<ver>-<arch>.tar.gz.sha256` and its signature
`alphaemu-<ver>-<arch>.tar.gz.minisig`. The architectures:

* `x86_64` - a static binary with the guest code translator (JIT; since
  1.01.08 with denser translated code, `jit.dense`: an HP C compilation in
  the guest takes about 18% less time on one vCPU with `jit.link = 1`);
* `aarch64` - a static binary with the guest code translator (JIT, since 1.00.53).

Inside the archive:

| File | What it is |
|---|---|
| `alphaemu` | the emulator |
| `samples/alphaemu-native.cfg` | a sample parameter file - start from it |
| `samples/` | other samples (DCL procedures, scripts) |
| `alphaemu_users_guide.pdf` | the User's Guide: devices, parameters, console, operation |
| `README.txt` | a short description |
| `EULA.txt` | the End User License Agreement |
| `NOTICES.txt` | third-party components, trademarks |
| `LICENSE-Apache-2.0.txt` | the Apache 2.0 licence (StarLet and `samples/`) |
| `LICENSE-musl.txt` | the licence of the musl library |
| `SHA256SUMS` | checksums of the kit's files |

### Checking the signature

The `kits` badge at the top is a weekly check in GitHub Actions: for every
release, on x86_64 and aarch64, the archives are downloaded, their `.sha256`,
signature and the kit's `SHA256SUMS` checked, and `alphaemu --version` run.

The archives are signed with a [minisign](https://jedisct1.github.io/minisign/)
key. A checksum only catches a broken download; a signature also catches a
swapped file: nobody can make one without the secret key. The public key
(also in the file `minisign.pub` of this repository):

```
RWQl4NAqFsHKkNoHkS52WSZSk+2kb+e58DWYpoi/jVFa6TqOTAm3Ph14
```

To check (the `minisign` package is in Debian, Ubuntu, Fedora and others):

```
minisign -Vm alphaemu-<ver>-<arch>.tar.gz -P RWQl4NAqFsHKkNoHkS52WSZSk+2kb+e58DWYpoi/jVFa6TqOTAm3Ph14
```

You must see `Signature and comment signature verified`. If minisign says
`Signature verification failed`, the archive is not the one we released: do
not run it, and tell us. All releases from 1.00.45 on are signed.

### Host requirements

* 64-bit Linux: x86-64 with the CMPXCHG16B instruction or aarch64 (ARMv8),
  the JIT on both;
* host memory of at least the guest memory plus some reserve; one host core
  per vCPU;
* for networking, TAP devices (root is needed); for `mem.lock` and
  `host.rt_prio`, the right to lock memory and to use real-time priorities;
* no DEC firmware.

### Quick start

```
sha256sum -c alphaemu-<ver>-<arch>.tar.gz.sha256
minisign -Vm alphaemu-<ver>-<arch>.tar.gz -P RWQl4NAqFsHKkNoHkS52WSZSk+2kb+e58DWYpoi/jVFa6TqOTAm3Ph14
tar xzf alphaemu-<ver>-<arch>.tar.gz
cd alphaemu-<ver>-<arch>
cp samples/alphaemu-native.cfg /full/path/alphaemu.cfg
# edit it: disk image paths, TAP
./alphaemu /full/path/alphaemu.cfg
```

At the `P00>>>` prompt:

```
P00>>> boot dka0
```

An excerpt of the sample parameter file is shown in the Russian part above.

### What you must bring

Your own OpenVMS Alpha V8.3 media and licences (PAKs) for OpenVMS and the
layered products you use. None of it is provided.

### Limitations

* Not in this release: the 53C810 SCSI adapter (so no tape or BACKUP to
  tape) and the DEC SRM console.
* Only OpenVMS Alpha V8.3 is verified; other systems are not.
* No graphics card, keyboard, mouse, floppy, USB or ATAPI CD-ROM; DECwindows
  runs on an X server of the host.
* At most four CPUs (eight on the GS80); a checkpoint is restored only by a build
  with the same checkpoint layout (otherwise the message `CKPTLAY`), with the same CPU count and memory, and holds no disk contents.
* aarch64: the speed depends on the host processor; the JIT is new there
  (since 1.00.53), checked on 1, 2 and 4 vCPUs (Neoverse-N1, Cortex-A72).
* The own console boots, sets and shows its variables and lists devices; it
  has no diagnostics and no firmware update.

### Bug reports

Use the Issues of this repository on GitHub
(https://github.com/SysMan-One/yaAlphaEmu/issues). Give the version (`--version`),
the architecture, your parameter file and a piece of the log.

### Support the project

To help AlphaEmu grow with a donation, tests or a bug report, see
`SUPPORT.md`.

### Licence

Free for non-commercial use (private and hobby use, teaching and learning,
non-profit research, evaluation before a commercial licence). Commercial use
needs a separate licence from the author. The terms are in `EULA.txt`;
third-party components are in `NOTICES.txt`. Sources are not distributed.
Bundling AlphaEmu in a commercial product or service needs the author's
written permission. Licence questions and commercial licences: zator@yandex.ru.

### Trademarks

DEC, Alpha, AlphaServer, OpenVMS and other names are trademarks of their
owners; see `NOTICES.txt`. AlphaEmu is not affiliated with them.

### Companion projects

See the table "Сопутствующие проекты / Companion projects" above: IA64Emu
(an HP Integrity (Itanium 2) emulator for OpenVMS I64 V8.4; AlphaEmu and
IA64Emu nodes work in one VMScluster) - ready, binary kits; MSCP-Hub (an MSCP
disk server on Linux for OpenVMS nodes: the cluster's disks and the boot of
AlphaEmu satellites by MOP) - ready, GPL v3 sources; yaVTERM
(encrypted terminal and file transfer for OpenVMS) - ready; yaDCX (OpenVMS
kit builder, X-02-00ECO01) - ready; yaDX (the DX file manager for OpenVMS and
its kits) - ready.
