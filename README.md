**[Download Antler 1.6.3](https://github.com/sanders60r/Antler/releases/download/v1.6.3/Antler-1.6.3.exe)**
is the direct link, but please take the time to read this whole page first.

[Help support the development of the Antler project by contributing to ensure its continuous improvement.](https://www.paypal.com/donate/?business=HPAFAKEF7BT34&no_recurring=0&item_name=Help+support+the+development+of+the+Antler+project+by+contributing+to+ensure+its+continuous+improvement.&currency_code=USD)

# Antler

<img width="1280" height="640" alt="antler-banner-1280x640" src="https://github.com/user-attachments/assets/70f9de35-69ef-4c63-8f93-ea3e829fa77c" />

**Antler reads, flashes and logs the engine computer in your Volvo (Bosch ME7 and
ME9), and it is built to be easy.** Plug in the cable, press one button, and
Antler works out your car, its software and the right logging file by itself.

It is made for owners working on their own car. You do not need to know which
platform you have, which file to load or which settings to pick.

> **Antler writes to your engine computer. A failed or wrong write can leave the
> car unable to start until it is recovered.** Use a battery charger while
> reading or flashing, keep a backup read of your ECU, and use it at your own
> risk. There is no warranty of any kind.

## The short version

1. Plug in the cable and switch the ignition on.
2. Press **Detect car**.
3. **If the dot on Detect car turns green and it says "Car detected", you are
   good to go.** Read, flash or log.

**If it does not turn green, press Send report and I will fix it.** That is the
whole idea: you should never have to work out what went wrong yourself.

**If your car answers but Antler does not know its software yet**, Antler asks
whether you want to add it. Press **Read my car** and Antler reads the engine
computer in one go (memory and flash on ME7, flash on ME9), then opens Send
report with your car's details filled in. Press Send, and your car gets added in an
upcoming update.

## What's new in 1.6.3

- **Logging:** the channel list columns can be dragged wider or narrower and keep
  their widths after a restart. A cut-off description shows in full when you point at it.
- **Fault codes:** the CEM, climate (CCM) and door (PDM) modules on P1 cars no
  longer fail with "Wrong data length" when another module talks at the same moment.
- **Logging and fault codes:** when the car does not answer at all (asleep, or the
  ignition off), the message says so and what to do. A log that fails to start no
  longer leaves an empty file behind.
- **Fueling, FKKVS:** the corrections now start at 70 % smoothing, 3 passes, and
  spread into empty neighbouring cells.
- **Logging, XP:** a Pressure choice (Stock / XP) for a bin with the XP patch on
  50GPHJ, 50GSHJ and the 50WRHJ H10, H9Z, Z8Z and Z6 builds. Boost and manifold
  pressure then read past 2560 mBar.

## From 1.6.2

- **A new, cleaner look.** Calmer colours, a tidier sidebar, and screens that
  keep their size instead of stretching to fill the window.
- **Logging:** the live tiles always fit their panel, with nothing to scroll.
  **Full window** and **Full screen** open the large view straight away.
- **Logging, Flex fuel:** the flex blend is always logged and always shown as a
  live tile. Flex fuel now means sensorless flex only; the option for the older
  sensor patch is gone for now.
- **Send report** and the other forms start empty. Only a detected car fills in
  its model, year and engine.
- **Get the update** opens this page, with the download and what's new.
- **Tuning tabs:** Save bin writes straight into the bin you loaded, with no
  copies or extra files. A bin changed by another program after you loaded it
  is not saved over.
- **Flash:** no copy is kept in a Flashed folder; corrected checksums are
  written into the file you flashed. The file is checked again when you press
  Write, so a change made after picking it is never lost.
- **50GSHJ:** seven channels in the second logging file now read from the right
  address.
- **Fueling, KRKTE / TVUB:** on the 1999-2001 softwares the injector dead times
  were read 20 % too high; they are now read and written at the right scale.
- **Boost control:** a duty ceiling above 100 % (stock on 10MMHJ and 10MQHJ) is
  shown as "no duty cap".
- **ME9, 2006 V50 / S40 (P010D500):** the logging file was checked address by
  address against the program and gains the fuel pressure sensor channel.
- **Fueling:** the injector tab now knows 50QFHJ, 50GRHJ, 60GPHJ, 60GSHJ and
  20N0MH, and tells the two 2XFEMH builds apart. FKKVS is found on all of them
  except 20N0MH.
- **Boost control:** 20KSHJ, 20NDMA, 20NGHJ, 50QFHJ, 50GRHJ, 40GMHJ, 60GPHJ and
  60GSHJ are now supported. On the 2003 2XFEMH the duty ceiling was read from the
  wrong place; it and the I-term, IAT and altitude maps now read right.
- **Ignition:** the knock blender supports 20N0MH and 30NESC, and shows the rpm
  and load axes on the 2003 2XFEMH.
- **Calibration tools (the HTML pages):** a 50WRHJ dataset with no definition of
  its own, such as 53WRA, uses the maps of the program it runs, as Antler does.
- **ME9 write:** Antler first reads the one area of the ECU that a write leaves as
  it is (about a minute), so the checksums match what is in the ECU. If the file
  differs from the ECU there, it asks before writing. The last 64 KB, which the
  write empties, now counts as empty in the checksums.
- **Logging, Full screen:** the live values no longer freeze after the monitor
  switches off and comes back.
- **Send report:** with a car detected, the older read and RAM dump it adds are
  only ones from that kind of car.

## From 1.6.1

- **Read: EEPROM** (Volvo ME7), next to Full flash and RAM only. Saves the ECU's
  512-byte EEPROM (fault memory, adaptations, configuration) in a few seconds,
  from the copy the engine software keeps in RAM: no boot loader, nothing
  written. Works on 2002 and newer ME7 ECUs; a RAM read saves it too. Each read
  comes with a .txt that says what each page holds. The file includes the ECU's
  security data, so keep it to yourself.

For VW / Audi over the K-line, on a worn or cheap cable:

- An answer garbled on the line is taken from the ECU's own resend (a 360101
  sends an answer again when its echo check fails) instead of failing the job.
- An ECU stuck repeating one answer, which a bad cable can cause at a high
  speed, is recognised within seconds. Antler says so plainly: ignition off for
  10 seconds, then on, and use a lower speed.
- The speed **Test** reads full-length answers twice and fails a speed if any
  answer came in garbled, so it no longer passes a speed the cable can't hold
  through a long read.
- **Read flash** on a noisy line drops to smaller blocks and reads on instead of
  stopping.
- **Send report** carries a CPU ROM read, names the car detected before a
  Disconnect, and no longer tells a PC with only a KKL cable that it has no
  cable driver.

## From 1.6.0

- Fueling: the injector tab (KRKTE / TVUB) now knows 30 more ME7 softwares,
  from the older 00 / 10 / 1X / 20 / 30 series to 40GMHJ and 50GNHJ.
- Fueling: FKKVS is found at its own address on 19 more softwares, so its
  injection-time axis is read right on the older ones.
- 10MMHJ: the injector tab works on it.
- VW / Audi: Check / Fix checksums refuses a Volvo file instead of reporting it
  as uncorrectable.
- VW / Audi: the speed Test no longer reports a good cable as stuck at 10400.
- VW / Audi 1037360101: **Read flash** works in the normal session through a
  small program Antler puts in the ECU's RAM (never flash or EEPROM) and takes
  out again. No programming session, so no flash attempt is counted, no P0602
  flag is set, and no ignition off is needed afterwards.
- VW / Audi 1037360101: **Read CPU ROM** saves the processor's own 32 KB
  start-up ROM, which on this ECU is what runs and differs from the flash's
  boot sector.
- VW / Audi 1037360101: the **Fast** logging method is in the public build.
- VW / Audi: **187500** in the Speed box and the speed Test. A 1 MB read on
  1037360101 takes about 1.5 minutes at 187500, 2.5 at 124800 and 6 at 38400.
  With an FTDI cable, set its Latency Timer to 1 ms (Device Manager, the COM
  port, Port Settings, Advanced).
- VW / Audi: the speed Test no longer takes EEPROM pages the ECU holds back for
  a cable fault.
- VW / Audi: Check / Fix checksums on a 2.7T (8D0907551M) car read no longer
  reports two false errors (the ECU's own flash counter is read as the factory
  file has it).
- **Reset** over Detect car is now called **Disconnect**.
- ME9: programs are named by their version (P010E500, P010G210 ...), not by the
  boot block's S-number, which several programs share.

## From 1.5.2

- **Reset**, over Detect car: ends the session with the car and forgets it,
  a full disconnect before the next car.
- Logging, **Full**: the live tiles now cover the whole screen and are sized
  to fit, every one of them, with nothing to scroll. Esc ends it.
- Logging, **Start monitor**: shows the channels ticked Live without saving a
  log file.
- Logging, **your own log profiles**: Save as keeps your ticks under a name,
  also after a restart.
- Logging: `<profile>` in the log file name, and a VolvoTools `.csv` channel
  list can be loaded like an `.xml`.
- Logging: Flex fuel tick box on the 50WRHJ H10 file, for a bin with the
  sensorless Flex Fuel patch.
- VW / Audi: the fast init wake-up is timed more exactly, and Log all keeps
  to the 24 channels the K-line carries.

## From 1.5.1

- **2006 V50 / S40 2.5T, ME9 program 1X25T05 P010C900** (software 30684642):
  after a Read, Antler loads this program's own logging file, 58 channels.
  After Detect car alone it is still logged by identifier.
- VW / Audi: Detect car puts the KKL cable the car answered on in the Cable
  box.
- VW / Audi: after a flash read Antler restarts the engine computer, so
  logging can start without ignition off and on.
- VW / Audi: **Read RAM**, and a **Test** button that finds the fastest speed
  your cable manages.
- VW / Audi: a new install starts at 38400 with fast init. Slow init is tried
  by itself when fast init gets no answer.
- VW / Audi: Audi A4 1.8T 4B0906018CH (software 1037360101) is known to the
  Ignition, Fueling and Boost control tabs: KFZW, FKKVS, TVUB, KFLDRL and
  KFLDIMX. No KRKTE for it yet.
- Send report: on a VW / Audi it now carries the flash read and the K-line
  record of each job, and names the cable. EEPROM reads are not sent.

## From 1.5

- **Read and Flash no longer stop at "The engine is running"** when the engine
  computer gives an engine speed no engine has (16383 rpm, seen on a 2006 V50).
  Antler asks again another way, and if it still can't tell, it asks you
  whether the engine is off.
- Battery: the engine computer's reading is only used when it agrees with the
  cable.
- ME9 software 30684642 (the 2006 program) is logged by identifier until its
  own logging file is checked on a car.
- VW / Audi: a KKL cable (FTDI, CH340, Prolific, CP210x) is found on its COM
  port and picked by itself.

## From 1.4

- **VW / Audi needs no Python any more.** Detect car, logging, fault codes,
  flash and EEPROM read and the checksum buttons all run inside Antler, with a
  KKL cable or a J2534 cable. There is nothing to install. Antler no longer
  puts Python files next to itself, and removes the ones 1.3 left there.
- VW / Audi logging: when Antler made the logging list itself, a channel whose
  address it could not confirm a second way is marked **unconfirmed** in the
  channel list.
- **Recover ECU** only takes the engine computer's own answer as caught.

## From 1.3

- **Recover an ECU that won't start** (ME7): on the Flash card, for a car left
  unable to start by an interrupted write. No Detect car needed.
- Tuning tabs: Save bin now saves into the bin you loaded and keeps one
  untouched copy beside it. The tabs share the same bin and logs as you switch.
- More cars: the 2007 ME9 program P010D600 in the tuning tabs, and Speed
  density logging on every 50WRHJ file.
- **VW / Audi ME7 (1.8T and 2.7T)** over the K-line, in the same screens: Detect
  car, logging, flash read and fault codes. Flashing a VW / Audi is switched
  off as a safeguard. (1.3 needed Python 3 installed for this; 1.4 does not.)

1.3.1 changes the VW / Audi side only:

- Antler carries no helper program any more. 1.3.0 unpacked one
  (`ME7Info.exe`) into a `VAG` folder next to itself; if your antivirus
  objected to 1.3.0, that is the likely reason. Run from the same folder,
  1.3.1 deletes that copy.
- For an ECU it does not know, Antler makes the logging list from your flash
  read by itself.
- Logging: a **5120 file** box, for cars running a 5120 file, so boost and the
  other pressures read true instead of half.

## From 1.2.0

- The 1999 S80 2.0T automatic (20S1 software) is now recognised, with its own
  logging file. The Ignition tab recognises it too.

From 1.1.0, released the same day:

- The 2007 V50 2.5T (ME9) has its own logging file, and the Fueling, Boost
  control and Ignition tabs recognise it.
- Log channel names are the same on every car.
- **Windows 11 with a Mongoose cable that will not connect:** Antler now points
  you to the driver fix (see [Cables](#cables)).
- Diagnostics: ABS fault codes now have names, and the later C30, S40, V50 and
  C70 ABS units can be read and cleared too.
- 50WRHJ cars: logging files are now named by the car's program
  (`50WRHJ-H9Z` and so on), so the name no longer shows another car's code.

The full list for every version is under **Patch notes** in Antler.

## A walk through Antler

### The welcome screen

Every time you open Antler it greets you with this screen, and after an update
it tells you so. It covers what Antler does, the three steps above, what has
been proven on real cars and what is coming next.

The **What's new** button takes you straight to the patch notes. Press
**Get started** when you are ready.

![Antler's welcome screen](screenshots/welcome.png)

### What's new

The patch notes list what changed in each version, in plain words, newest first.
You can open them any time from **Patch notes** in the bottom-left corner.

![Antler's patch notes for 1.1.0](screenshots/patch-notes.png)

### The main screen

Everything is on one screen, with the tabs down the left: **Read / Flash**,
**Logging** and **Diagnostics** for working with the car, then **Boost
control**, **Fueling** and **Ignition** for the tuning tools.

**Detect car is the only button you need to press first.** It finds your car,
reads the VIN and the software in the engine computer, and fills in the top bar
for you: software, flash size, logging file, car and VIN. The VIN stays hidden
until you press **Show VIN**. When the dot on the button turns green, the car is
recognised and everything else is set up. Until then it is red, and the buttons
that need the car say **Detect car first**.

- **Read** saves a full copy of your engine computer to a `.bin` file. Do this
  first; it is your backup. Nothing is written to the car.
- **Flash** writes a `.bin` to the engine computer. Antler checks the file
  before anything is written and tells you in plain words if something does not
  look right. It also shows your battery voltage and warns you when it is low.
  Before a flash read or a write, Antler checks that the engine is not running
  and asks you to switch it off and turn the key back to position II.
- **When a read finishes, a Send this read button appears.** One press
  sends that `.bin` straight to me. No hunting for files, no attaching anything
  to an email.

![Antler's Read / Flash screen](screenshots/read-flash.png)

### Send report

**Send report** sits in the bottom-left corner. If there is an error, or your
car is not detected, press it, fill in your name and car, and I will get it
sorted. A report always carries your newest flash read and RAM dump, so there
is nothing to attach by hand.

![The Send report form](screenshots/send-report.png)

### Logging

Antler has the logging files for the common ME7 and ME9 software built in, and
the filter box finds one by name. Here the list is narrowed to the 50WRHJ
files, which are now named by the car's program:

![Antler's Logging screen, the built-in logging files filtered to 50WRHJ](screenshots/logging.png)

**If your car was detected, you will never see that list.** Detect car has
already picked the right file, and the screen opens ready to log. Here it is
with a logging file loaded and the **Boost control** log profile picked:

![Antler's Logging screen with the Boost control log profile](screenshots/logging-ready.png)

- **Start logging** is ready to go once the car is detected. Press it to start,
  and again to stop.
- **Log profile** picks the channels for one job: **Boost, fueling & ignition**,
  **Boost control**, **Fueling**, **Ignition**, or **Full (everything)**. Fewer
  channels means each one is read more often, so the log is cleaner. You can
  still tick or untick single channels, in the **Log** column for the file and
  the **Live** column for the tiles.
- Live values show as big, easy-to-read tiles. Boost switches between mBar and
  PSI with the small slider on its tile.
- The units button next to **5120** sets vehicle speed to MPH or km/h, in the
  log file and on the tiles. Antler remembers your choice.
- **When you stop a log, a Send this log button appears.** One press
  sends that log straight to me.
- **5120**, **Speed density** and **Flex fuel** are for cars with those specific
  custom setups. **Leave them alone unless you know your car needs them.**

Reads, logs and everything else Antler saves are kept in tidy folders next to
the program, so nothing ends up scattered around your computer.

**Your log, opened in MegaLogViewer.** This is a real Antler log from a 2013
C30 T5 (ME9), taken with a DiCE cable: 56 channels at about six samples a
second. Boost, wastegate duty, pedal, RPM, airflow, load, knock, lambda and
fuel pressure are all there, named and scaled, straight from the built-in
logging file.

![An Antler log from a 2013 C30 T5 open in MegaLogViewer](screenshots/megalog.png)

### Diagnostics

Read your engine computer's fault codes with one press. **Engine codes are the
real fault descriptions for your Volvo, taken from Volvo's own dealer database,
not generic OBD codes.** You can clear them from the same screen.

The other modules can be read and cleared too: pick the gearbox, brakes (ABS),
steering angle sensor, airbag (SRS), central module, dash and so on from the
**Module** list, or press **Scan all modules** to ask them all at once. **ABS
codes now have names as well.** Codes from the other modules are shown by
number, the way VIDA writes them (`SRS-00D5`). On the later C30, S40, V50 and
C70, the ABS unit is in the list as its own entry and is included in Scan all.

Clearing an airbag or ABS code does not fix anything: if the light comes back,
have the system checked.

![Antler's Diagnostics screen with the Module list open](screenshots/diagnostics.png)

### Boost control, Fueling and Ignition

**These tabs are for advanced users.** They are for people who edit their own
maps and know what those maps do. If you only read, flash and log, you can leave
them alone.

Each tab holds the tuning tools for one job. They used to be separate programs
of mine:

- **Boost control**: **LDRPID boost**, the wastegate pre-control maps.
- **Fueling**: **FKKVS**, the fuel correction map worked out from lambda and fuel
  trims, and **KRKTE / TVUB**, the injector constant and dead time (the first
  step after an injector change).
- **Ignition**: **KFZW knock**, the base ignition maps, pulled back where your
  logs show knock.

Along the top of each tab:

- **From logs** is the tools themselves. They never talk to the car: each takes a
  `.bin` and your logs, works out a correction, and saves a new `.bin`.
- **Live (coming soon)** is where live tuning is coming: changing the car while
  it runs, with no flash in between.
- **Reads folder** and **Logs folder** open the folders Antler saves into, and
  **Log for this** takes you to Logging with the right log profile already
  picked.

The tools all work the same way:

- **Drag and drop.** Drop the bin and the CSV logs anywhere on the window and
  the tool on screen takes them both, or use **Open bin** and **Add logs**.
  Antler recognises the software in the bin (ME7 and ME9) and finds the maps by
  itself.
- **Your original file is never changed.** A tool saves a new file into
  `Calibrations\Output` next to Antler, and never over an earlier one.
- **Flash this file** hands the saved bin to Read / Flash. Antler corrects the
  checksums when it writes.
- **Nothing is uploaded.** Everything is worked out on your own PC.

> The examples below are here to show what the tools can do. They use a real
> read and four real logs from one car (72WRA software), sent in through
> Antler, but they were not picked as examples of good tuning data.

#### KFZW knock (Ignition)

Open a bin with **Open bin** and the knock tool reads the base ignition maps
straight from it. **Pull** sets how much of the knock in the logs is taken out,
**Smooth** how much the change spreads into the cells around it, and **Snap**
rounds the result to the ECU's steps.

![The Ignition tab, ready for a bin](screenshots/ignition.png)

Here is the 72WRA read just after it was opened. Antler names the software and
finds all four KFZW maps:

![The KFZW knock tool with a bin loaded](screenshots/cal-knock-bin.png)

Add the logs and the map updates at once. These are the default settings: half
of the knock the logs show is taken out of each cell, with light smoothing into
the cells around it. The red cells are the ones that changed: 41 of them, by at
most 3 degrees.

![The ignition map after the logs are added, at the default settings](screenshots/cal-knock-result.png)

The **Knock** view shows how much knock the logs themselves hold, cell by cell
(here the average of all samples in each cell). The worst cell is about four
and a half degrees, in the high-load rows.

![The Knock view: the knock found in the logs, per cell](screenshots/cal-knock-knock.png)

This is the same bin and logs with the settings turned up: all of the knock
taken out, and heavy smoothing. Now 71 cells change.

![The same bin and logs with a full pull and heavy smoothing](screenshots/cal-knock-turned-up.png)

Smoothing matters more than it looks. I have seen more knock in logs caused by a
jumpy timing table than by real pre-detonation, so you want a good, smooth
timing map, especially in the high-load rows.

#### LDRPID boost (Boost control)

A modern update of a tried and true method that has been in use for years. The
original write-up is on the Nefmoto forums:
[Actual pre-control in LDRPID](https://nefariousmotorsports.com/forum/index.php?msg=102466).

**This tool is only for cars that need it:** an upgraded turbo, a custom
wastegate actuator and the like.

It does two jobs. **Generate from fixed-duty pulls** builds the maps from logs
where each pull is held at one fixed wastegate duty, and **Check and correct
from full-throttle logs** measures a calibration against ordinary
full-throttle pulls in one gear.

When you open a bin, the tool reads everything it needs from it and shows it
before you add a single log: the software, the pressure scale, the rpm and duty
axes, and the boost-control settings that limit the result. Here it is with the
72WRA read open:

![The Boost control tab with a bin open](screenshots/boost-control.png)

From the logs, the tool calibrates the wastegate maps (**KFLDRL** and
**KFLDIMX**), so that when the tune asks for a given boost pressure the engine
computer knows which duty reaches it. If the logs are not good enough for that,
it tells you why in amber, for example when there is no full-throttle pull long
enough in one gear.

#### FKKVS (Fueling)

My bread and butter. FKKVS corrects the fuel trims for aftermarket or upgraded
injectors.

![The Fueling tab, FKKVS](screenshots/fueling.png)

With the 72WRA read and the same four logs: Antler finds FKKVS in the bin
(16 × 16 here) and checks its location, then works out a correction from about
8,900 samples. Red cells get more fuel, blue cells less. Click a cell to lock it
at its original value. **Change %**, **Hits**, **Measured error** and **Spread %**
show where each number came from.

![The FKKVS tool after a pass on the 72WRA read](screenshots/cal-fkkvs.png)

**KRKTE / TVUB** is the step before this one. It separates the injector constant
from the dead time, so that FKKVS only has to carry what those two leave behind.
Log a warm engine at idle, light cruise and steady part load, with a pull or
two.

![The Fueling tab, KRKTE / TVUB](screenshots/injector.png)

**Long-term fuel trims have to be switched off while you log for the fuel
tools.** Otherwise the engine computer keeps learning and the logs are not
useful. That is done with NOLRA, and the Fueling tab reminds you of the values:

| Engine computer | Trims on | Trims off |
|---|---|---|
| ME7, 2004 and older | `04` | `07` |
| ME7, 2005 and newer | `84` | `87` |
| ME9 | `24` | `27` |

These are raw hex values. Always switch your editor to hex when you edit NOLRA.

### Updates

Antler checks for a newer version each time it starts. When there is one, the
bottom-left corner tells you, as in this copy of 0.9.31 announcing 1.1.0. Press
**Get the update** to open the download page. Please stay up to date: each
version fixes things and supports more cars.

![Antler 0.9.31 showing that version 1.1.0 is out](screenshots/update.png)

## What has been tested

| Feature | Status |
|---|---|
| ME7 on P2 (S60/V70/S80/XC90, 2001-2005+): detect, read, flash, log | Tested on several cars |
| ME9 on P1 (C30/S40/V50/C70): detect, read, log | Tested on four cars. Two reads of one car, two days apart, were identical |
| ME9 on P1: flashing | Worked on one car (2011 C30 T5, DiCE cable), confirmed by reading the ECU back: identical to the file flashed |
| P80 ME7 (10-series software): detect, read, flash, log | Tested on one car (1999 C70, 10J0MG, 512 KB) |
| Diagnostics: reading engine fault codes | Tested on two ME9 cars |
| Diagnostics: other modules, scan and clear | Not yet confirmed on a car |
| Diagnostics: ABS code names, later P1 ABS (new in 1.1.0) | Not yet confirmed on a car |
| Tuning tools (Boost control, Fueling, Ignition) | They work from files, not from the car. Each gives the same output as the stand-alone tool it replaces, checked on several hundred bin and log sets |
| Battery voltage reading and **Send this read** | Not yet confirmed on a car |
| Engine-running check before a flash read or a write | Not yet confirmed on a car |
| "Your car is not in Antler yet": the one-go read and report | Not yet confirmed on a car |
| Log profiles and MPH / km/h | Not yet confirmed on a car |
| Mongoose driver-fix pointer on Windows 11 (new in 1.1.0) | Not yet confirmed on a PC with the problem |
| Recovery after an interrupted write, "Wake up car" | Not yet tested on a car |
| Recover an ECU that won't start (ME7) | Works in Antler's emulator with the real loaders of 17 ME7 softwares (2000-2007). Not yet tested on a car |
| VW / Audi ME7 over the K-line: detect, log, flash read, EEPROM read | Worked on one car (2001 Audi A4 1.8T, 4B0906018CH, KKL cable; 1 MB read in 6 minutes at 38400) |
| VW / Audi: fault codes, Read RAM, speed Test, J2534 cables | Checked against a simulated engine computer. Not yet confirmed on a car |

## Cables

Cables used so far: Drew Technologies Mongoose (JLR) and Volvo DiCE (the ME9
flash above was done with a DiCE). Any J2534 cable with a 32-bit driver should
work.

**Mongoose on Windows 11.** A Windows 11 update breaks the Mongoose driver, so
the cable stops connecting. When Antler sees that happen on Windows 11, it
offers the fix:
[Broken Mongoose SuperJ2534 Windows driver fix](https://svdns.info/2026/06/02/broken-mongoose-superj2534-windows-driver-fix/).
It works; follow the steps on that page exactly. The update only changes the
Mongoose driver, not your Windows security settings.

## Getting started

1. Download the latest `Antler-x.y.z.exe` from the
   [Releases](../../releases) page.
2. **Put it in a folder of its own** (for example `Documents\Antler`) before
   running it. Antler saves your reads, logs and settings next to itself, so
   they would otherwise end up loose in your Downloads folder.
3. Install the driver for your J2534 cable if you have not already.
4. Connect the cable to the car, switch the ignition on, start `Antler-x.y.z.exe`.
5. Press **Detect car** before anything else.

Needs Windows 10 or 11. Nothing else has to be installed.

**Current releases are test builds.** Each one stops opening 14 days after it
was built, so that feedback always comes from a recent version (the bottom-left
corner shows how many days are left). Antler tells you when a newer version is
out; get it from the Releases page. Your reads, logs and settings are not
touched when a build runs out.

Antler keeps everything next to its exe: `Reads\`, `Logs\`, `Flashed\`
(backups and copies of what was written), `Calibrations\Output\` (bins saved
by the tuning tools), `Reports\`, `antler.log` and `Antler.settings`.

### Windows or antivirus warnings

Antler is new and its releases are not code-signed yet, so Windows SmartScreen
or an antivirus program may warn about it. Only download it from this
repository's Releases page.

## Privacy

Antler sends nothing about you or your car by itself.

- **When it starts**, Antler asks GitHub for the newest Antler version number, so
  it can tell you when an update is out. Nothing is downloaded or installed. A
  test build also asks a public web server (Microsoft, Google or Cloudflare)
  what the date is, to know when its 14 days are up.
- **Send report** uploads only when you press it. It sends the details you type
  in the form, the car's VIN, this session's ECU reads and logs, your newest
  flash read and RAM dump (even from an earlier session), `antler.log` and
  `Antler.settings`. After a "Read my car" read the form opens by itself, but
  nothing is sent until you press Send. To work out why a cable is not found, a
  report also lists the Windows version, the cable drivers on the PC and any USB
  devices that look like a cable or have no driver (type and description only,
  no serial numbers).
- **Send this log** and **Send this read** also upload only when you press them.
  Each sends one file (the log as a CSV, or the read as a `.bin`, exactly as it
  was saved), the car's VIN and software, and the name and gearbox from the last
  report form if you filled one in.
- **The tuning tools** send nothing. They work on your PC from the files
  you give them.

If something could not be sent because there was no internet, Antler sends it
the next time it is opened. Everything that is sent goes to the project
maintainers and is used to fix problems and add support for more software
versions.

## Credits

- **Antler** by [sanders60r](https://github.com/sanders60r) (also
  [s60rawr](https://github.com/s60rawr)).
- **prometey1982** - [VolvoTools](https://github.com/prometey1982/VolvoTools), the
  flashing and logging engine Antler is built on, used with permission.
- The people credited in the [VolvoTools README](https://github.com/prometey1982/VolvoTools#readme): dream3R, rkam,
  jazdw and maZer.GTi.
- [rlinewiz](https://github.com/rlinewiz), developer of OpenMoose, and the wider
  Volvo tuning community, for logging definitions, testing and ECU reads.
- The VW / Audi side follows free community work from the
  nefariousmotorsports.com (NefMoto) world: **mki**'s ME7Logger and ME7Info
  (file format and variable definitions), **Tony**'s NefMoto flashing and
  seed/key methods, the **ME7Sum** checksum method, and the Flash Suite
  project's me7suite, which Antler's K-line code is a port of.
- [TysiacSzescset](https://github.com/TysiacSzescset) and
  [VolvoMagicTunerStudio](https://github.com/TysiacSzescset/VolvoMagicTunerStudio-releases),
  the inspiration that set Antler off down this path.

## License

Antler is free to download and use. Its source code is not published.

The flashing and logging engine inside Antler is
[VolvoTools](https://github.com/prometey1982/VolvoTools) by prometey1982, used
with his permission. That code remains his; contact him before reusing it.
