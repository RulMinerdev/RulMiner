# RulMiner

**Pearl (PRL) GPU miner for NVIDIA RTX 50-series (Blackwell) cards. Windows, Linux and HiveOS. 0.5% dev fee.**

![Windows](https://img.shields.io/badge/Windows-10%2F11-blue) ![Linux](https://img.shields.io/badge/Linux-Ubuntu%2022.04%2B-yellow) ![HiveOS](https://img.shields.io/badge/HiveOS-custom%20miner-orange) ![NVIDIA](https://img.shields.io/badge/NVIDIA-RTX%2050--series-76b900) ![Fee](https://img.shields.io/badge/dev%20fee-0.5%25-red) [![Discord](https://img.shields.io/badge/Discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/bYCbn25QGA)

Website: **[rulminer.com](https://rulminer.com)** · Help, tuning tips and Pearl chat: **[RulMiner Discord](https://discord.gg/bYCbn25QGA)**

## Download

| Your system | Version | File |
|---|---|---|
| **Windows 10 / 11** | 3.6.1 | [`RulMiner-Lite-3.6.1.zip`](https://github.com/RulMinerdev/RulMiner/releases/download/v3.6.1/RulMiner-Lite-3.6.1.zip) |
| **Linux** (Ubuntu 22.04 or newer, and others) | 3.6.1 | [`RulMiner-3.6.1-linux.tar.gz`](https://github.com/RulMinerdev/RulMiner/releases/download/v3.6.1/RulMiner-3.6.1-linux.tar.gz) |
| **HiveOS** | 3.6.1 | [`rulminer-3.6.1.tar.gz`](https://github.com/RulMinerdev/RulMiner/releases/download/v3.6.1/rulminer-3.6.1.tar.gz) (use the link as the install URL) |

**Only download from this GitHub page.** Modified "no fee" copies often contain malware. The checksum is on each [release page](../../releases), and the engine checks its own signature at start.

## How to set it up: Windows

1. **You need** a PC with an NVIDIA RTX 50 card, Windows 10 or 11, and your Pearl wallet address. No Pearl wallet? A Kryptex account (`krx...`) works too, and pays in Bitcoin. The miner only needs the address: never type your wallet password or recovery words anywhere.
2. **Install the newest NVIDIA driver** and restart the PC.
3. **Download** [RulMiner-Lite-3.6.1.zip](https://github.com/RulMinerdev/RulMiner/releases/download/v3.6.1/RulMiner-Lite-3.6.1.zip). Right-click the zip, choose **Extract All**, and open the new `RulMiner-Lite` folder. Don't start it from inside the zip.
4. **Right-click `RulMiner-Lite.bat` and choose Edit** (on Windows 11 it can be under "Show more options"). Put your address in the WALLET line and any name for this PC in the WORKER line. Keep the quotation marks. For example:
   ```
   Before:
     set "WALLET=PUT_YOUR_WALLET_HERE"
     set "WORKER=rig1"
   After:
     set "WALLET=prl1p9x...the rest of your address...7k2"
     set "WORKER=gamingpc"
   ```
5. **Pool:** Kryptex is already set, so you can leave it. For HeroMiners or LuckyPool, put `rem ` in front of the Kryptex line and take `rem ` away in front of the pool you want. Only one pool line may be active, and a `krx...` account works only with Kryptex. For example, HeroMiners:
   ```
   rem set "POOL=stratum+ssl://prl-us.kryptex.network:8048"
   set "POOL=stratum+ssl://us2.pearl.herominers.com:1200"
   ```
6. **For the first run, leave the TUNE lines empty.** Your card runs at its normal clocks and is slower than our numbers. RTX 5070, 5070 Ti, 5080 or 5090: power save is on by default. It is experimental, and a card that can't hold it can freeze the PC, so save your work first. To start without it, change `set "POWERSAVE=auto"` to `set "POWERSAVE="`.
7. **Save the file, close it, and double-click `RulMiner-Lite.bat`.** If Windows says "Windows protected your PC" and you downloaded it from our GitHub page, click **More info**, then **Run anyway**. On an RTX 5070 or higher, or with a TUNE line, Windows also asks for administrator: click **Yes**.
8. It works when the top of the screen says **POOL CONNECTED** and each card shows a speed in TH/s. The speed needs about a minute to settle. The first line with **ACCEPT** is your first accepted share, usually within a few minutes. For example, part of our own tuned rig's screen:
   ```
   RulMiner v3.6.1  |  PEARL  |  POOL CONNECTED
   GPU  MODEL            TH/s  TEMP  FAN   W / CAP
   GPU0 5060 Ti         114.8   49C  75% 139.1/180
   [12:50:53] GPU0  ACCEPT | 10.99M diff | Luck 73%
   ```
9. **To stop,** close the window. To start it with Windows, double-click `Start-with-Windows.bat` once.
10. **Later, if you want: set your own clocks.** One TUNE line per card, in this order: offset, core lock, memory lock, fan, power. Empty means normal. This is an overclock, and a card that can't hold it can freeze the PC, so start low and save your work first. For example, card 0 at offset +300, core lock 2900 and fan 75%:
   ```
   set "TUNE0=300,2900,,75,"
   ```

**You set the clocks.** Fill in a TUNE line for each card (`README-LITE.txt` shows how to start low and what our cards run), or use your own tool. Without a tune your card runs at its normal clocks and mines slower than the speeds below. **Tuning is an overclock / undervolt: a card that can't hold it can freeze the screen or the whole PC, more than once, and you can lose unsaved work in other apps.**

**RTX 5070, 5070 Ti, 5080 and 5090:** power save is on by default, whatever clocks you run. It is experimental, we have only tried it on one RTX 5070 Ti, and a card that can't hold it can crash or freeze the PC, so save your work first. To turn it off, set `set "POWERSAVE="` in the same file. `README-LITE.txt` in the download has the settings.

## How to set it up: Linux

1. **You need** a 64-bit Linux from 2022 or newer (Ubuntu 22.04, Debian 12, Fedora 35, or newer), an NVIDIA RTX 50 card, and your Pearl wallet address or Kryptex account (`krx...`).
2. **Install NVIDIA driver 570 or newer with the open kernel modules,** then restart. RTX 50 cards don't work with the closed ones. On Ubuntu:
   ```
   sudo apt update
   sudo apt install nvidia-driver-580-open
   sudo reboot
   ```
3. **Check the driver.** This must list your card:
   ```
   nvidia-smi
   ```
4. **Download and unpack it:**
   ```
   wget https://github.com/RulMinerdev/RulMiner/releases/download/v3.6.1/RulMiner-3.6.1-linux.tar.gz
   tar -xzf RulMiner-3.6.1-linux.tar.gz
   cd RulMiner-linux
   ```
5. **Open the settings** with `nano settings.conf`. Put your address after `WALLET=` and a name for this PC after `WORKER=`. Kryptex is already set as the pool. For another pool, put `#` in front of the Kryptex line and take the `#` away in front of the pool you want. Save with Ctrl+O and Enter, close with Ctrl+X. For example, with HeroMiners:
   ```
   WALLET=prl1p9x...the rest of your address...7k2
   WORKER=linuxpc
   #POOL=stratum+ssl://prl-us.kryptex.network:8048
   POOL=stratum+ssl://us2.pearl.herominers.com:1200
   ```
6. **Start it.** It runs as a normal user, no sudo:
   ```
   ./start.sh
   ```
7. It works when the top of the screen says **POOL CONNECTED** and each card shows a speed in TH/s. The speed needs about a minute to settle. The first line with **ACCEPT** is your first accepted share, usually within a few minutes. For example, part of our own tuned rig's screen:
   ```
   RulMiner v3.6.1  |  PEARL  |  POOL CONNECTED
   GPU  MODEL            TH/s  TEMP  FAN   W / CAP
   GPU0 5060 Ti         114.8   49C  75% 139.1/180
   [12:50:53] GPU0  ACCEPT | 10.99M diff | Luck 73%
   ```
8. **To stop,** press Ctrl+C. To start it with the PC, follow the steps in `README-LINUX.txt` in the same folder.

You set clocks and fans with your own tool. RulMiner does not change them on Linux. Starting with the PC, FP8 and help with problems are in `README-LINUX.txt` in the download. Tested on our rig with five RTX 5060 Ti cards on an Ubuntu 22.04 based system. A normal Ubuntu, Debian or Fedora install is not tested yet: tell us how it goes.

## How to set it up: HiveOS

1. **Driver:** RTX 50 cards need NVIDIA driver 570 or newer with the **open** kernel modules. In the rig's Hive Shell, run this and then reboot the rig:
   ```
   nvidia-driver-update --open --force 580.173.02
   ```
2. **Wallet:** in HiveOS, add a wallet with coin PRL and your Pearl wallet address, or your Kryptex account (`krx...`).
3. **Clocks first.** Set your clocks and fans in the OC profile before the miner starts for the first time. Don't start with the clocks our own cards run. A careful start for an RTX 5060 Ti: core lock 3100, offset +300, memory lock 810, fans 75%. Start lower on other cards. The memory lock is a fixed memory clock, never a memory offset. Stop the miner before you change it: changing it while a card mines has crashed the driver on our cards.
4. **Make a flight sheet:** Coin **PRL**, your wallet, Pool **Configure in miner**, Miner **Custom**. Open the miner's setup and fill in:
   ```
   Installation URL:
     https://github.com/RulMinerdev/RulMiner/releases/download/v3.6.1/rulminer-3.6.1.tar.gz
   Miner name:                  rulminer
   Hash algorithm:              pearlhash
   Wallet and worker template:  %WAL%
   Pool URL, one of these three:
     Kryptex:     stratum+ssl://prl-us.kryptex.network:8048
     HeroMiners:  stratum+ssl://us2.pearl.herominers.com:1200
     LuckyPool:   pearl-us-east.luckypool.io:3360
   ```
5. **Start it:** save the flight sheet and apply it to your rig. HiveOS downloads the miner by itself. RulMiner uses the rig's HiveOS name as the worker name.
6. It works when the rig's page shows a speed in TH/s and accepted shares. To see the miner's own screen, type `miner` in Hive Shell. Leave it with Ctrl+A, then D.

RulMiner does not change clocks on Linux. More about HiveOS is on the [3.6.1 release page](https://github.com/RulMinerdev/RulMiner/releases/tag/v3.6.1) and in the README inside the archive. On an older version? Change the installation URL to the one above and apply the flight sheet again. Tested on one HiveOS rig (5x RTX 5060 Ti).

## Why RulMiner

- **0.5% dev fee.** You mine 3 hours 19 minutes, then 1 minute goes to the developer, on the pool you are mining on. The window shows when it starts and ends. A fee minute that can't run is skipped and never made up later.
- **Your own tuning** (Windows). One TUNE line per card: offset, core lock, memory lock, fan, power limit. No Afterburner needed. Cards go back to stock when you close the window.
- **Automatic tuning, if you want it** (Windows, off by default). For the RTX 5060, 5060 Ti and 5070 Ti: `set "AUTOTUNE=1"`. If a card has trouble, it goes a step lower and remembers it.
- **Keeps running.** It restarts itself after a crash or a frozen card (up to 3 times), and moves to your backup pools if your pool goes down.
- **Watches the heat.** A card at 80 °C pauses and mines again once it is 10 °C cooler. The other cards keep going.
- **Prepared for Pearl's FP8 fork, not yet tested on a real FP8 pool.** When your pool sends its first FP8 job, RulMiner is built to switch by itself. A low memory lock makes FP8 slower: on Windows, close Lite and start it again after the switch; on Linux and HiveOS, stop the miner, take the memory lock off, then start it again. The pools have not published the FP8 format yet.
- **Stats for your own tools.** An optional JSON page on your own PC, without your wallet in it.

## Speeds on our own cards

Windows, RulMiner Lite 3.6.0, HeroMiners, tuned clocks, 75-80% fans. Speed and power as the miner and the cards report them.

| Card | Speed | Card power | Settings |
|---|---|---|---|
| RTX 5070 Ti | 213.1 TH/s | 232 W | lock 3000, +475, memory 810 |
| RTX 5060 Ti | around 115 TH/s, depending on your clocks | 129-156 W | lock 3130, +475, memory 7001 |
| RTX 5060 | 95.3 TH/s | 131 W | lock 3130, +475, memory 7001 |

On 3.5.0 the same RTX 5070 Ti made 212.5 TH/s at 242 W, at the same clocks. Yours depends on the card, the clocks and the cooling, and not every card can hold +475. More in **[BENCHMARKS.md](BENCHMARKS.md)**.

## New in 3.6.1

A small update to keep things running steady. Nothing to set.

- Steadier speed on some desktop RTX 5060 Ti cards, and one more check at the start on those cards.
- HiveOS: smaller logs, so a rig that mines for weeks does not run low on memory.
- A download for normal Linux PCs, such as Ubuntu.

## From 3.6.0 (Windows)

- RTX 5070 Ti: less power and a little faster at the same clocks. RTX 5060 and 5060 Ti: a little faster.
- Automatic tuning, optional, off by default.
- Power save (experimental) for the RTX 5070, 5070 Ti, 5080 and 5090, on by default. We have only tried it on one RTX 5070 Ti. To turn it off: `set "POWERSAVE="`.
- Shares are sent the moment they are found.
- About how much your cards earn per day, on screen.

Older versions: see the [release list](../../releases).

## FAQ

**Windows says "Windows protected your PC".** RulMiner has no paid Windows certificate yet. If you downloaded it from this page, click **More info**, then **Run anyway**.

**My antivirus flags it.** Some versions were flagged by Microsoft Defender as "Bearfoos.A!ml", a machine-learning guess that can hit unsigned mining programs. Download only from this page and compare the zip's SHA-256 with the one on the release page before you decide to allow it. To see your zip's SHA-256, open PowerShell in its folder and run `Get-FileHash .\RulMiner-Lite-3.6.1.zip`.

**Why does it ask for administrator?** To set clocks, fans, the power limit and voltage. Without tuning and power save, mining does not need it. `Start-with-Windows.bat` (optional) also asks once.

**What does it connect to?** (Windows Lite)
- Your pool, and your backup servers if you set them. In the fee minute it opens a second connection to that same pool.
- GitHub, to see if a newer version is out. Lite tells you, but never installs anything by itself. On Linux and HiveOS it also only tells you, unless you turn automatic updates on. One exception: if your version can't mine Pearl's new work after the FP8 fork, it installs the new signed version. `RULMINER_NO_UPDATE_CHECK=1` turns that off too.
- Coinbase (CoinGecko as backup) for Pearl's price and WhatToMine for Pearl's block reward and difficulty.
- Your pool's own stats page, for your worker's numbers. It uses your wallet or account name, which that pool already has.

Apart from your pool, none of them get your wallet. To turn off everything except your pool, add these two lines under the API line: `set "RULMINER_OFFLINE=1"` (price and stats pages) and `set "RULMINER_NO_UPDATE_CHECK=1"` (GitHub). On Linux start it with `RULMINER_OFFLINE=1 RULMINER_NO_UPDATE_CHECK=1 ./start.sh`.

**Which cards work?** NVIDIA RTX 50-series only. No AMD, no older NVIDIA cards. We tested the RTX 5060, 5060 Ti and 5070 Ti.

**Can I leave a card out?** Yes. Put its number on the EXCLUDE line of `RulMiner-Lite.bat` (Windows) or `settings.conf` (Linux).

**Is 3.6.1 out for Linux and HiveOS?** Yes. There you set the clocks yourself. Automatic tuning and power save are only in the Windows version.

**What happened to the full app with the dashboard?** Its last version is 3.3.5. New versions are Windows Lite, Linux and HiveOS.

## License

RulMiner is free to use under the terms in `LICENSE.txt` (no modified or redistributed builds). Third-party notices are in `THIRD-PARTY-LICENSES.txt`. Both files are in every download.