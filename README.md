# RulMiner

**Pearl (PRL) GPU miner for NVIDIA RTX 50-series (Blackwell) cards. Windows and HiveOS / Linux. 0.5% dev fee.**

![Windows](https://img.shields.io/badge/Windows-10%2F11-blue) ![HiveOS](https://img.shields.io/badge/HiveOS%20%2F%20Linux-custom%20miner-orange) ![NVIDIA](https://img.shields.io/badge/NVIDIA-RTX%2050--series-76b900) ![Fee](https://img.shields.io/badge/dev%20fee-0.5%25-red) [![Discord](https://img.shields.io/badge/Discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/bYCbn25QGA)

Website: **[rulminer.com](https://rulminer.com)** · Help, tuning tips and Pearl chat: **[RulMiner Discord](https://discord.gg/bYCbn25QGA)**

## Download

| Your system | Version | File |
|---|---|---|
| **Windows 10 / 11** | 3.6.0 | [`RulMiner-Lite-3.6.0.zip`](https://github.com/RulMinerdev/RulMiner/releases/download/v3.6.0/RulMiner-Lite-3.6.0.zip) |
| **HiveOS / Linux** | 3.5.0 | [`rulminer-3.5.0.tar.gz`](https://github.com/RulMinerdev/RulMiner/releases/download/v3.5.0/rulminer-3.5.0.tar.gz) (use the link as the install URL) |

**Only download from this GitHub page.** Modified "no fee" copies often contain malware. The checksum is on each [release page](../../releases), and the engine checks its own signature at start.

## Quick start: Windows

1. Install a current NVIDIA driver.
2. Unzip the folder anywhere, for example `C:\RulMiner-Lite`.
3. Right-click `RulMiner-Lite.bat`, choose **Edit**, and fill in three lines:
   - **WALLET**: your Pearl wallet (`prl1...`), or your Kryptex account (`krx...`) to be paid in Bitcoin
   - **WORKER**: a name for this PC
   - **POOL**: Kryptex is already set. For HeroMiners or LuckyPool, put `rem ` in front of the Kryptex line and remove `rem ` in front of the pool you want. A `krx...` account works only with Kryptex.
4. Save, then double-click `RulMiner-Lite.bat`. Windows asks for administrator if you set a TUNE line or have an RTX 5070, 5070 Ti, 5080 or 5090. Close the window to stop.

**You set the clocks.** Fill in a TUNE line for each card (`README-LITE.txt` shows how to start low and what our cards run), or use your own tool. Without a tune your card runs at its normal clocks and mines slower than the speeds below. **Tuning is an overclock / undervolt: a card that can't hold it can freeze the screen or the whole PC, more than once, and you can lose unsaved work in other apps.**

**RTX 5070, 5070 Ti, 5080 and 5090:** Lite lowers a second voltage by 15 mV while it mines, whatever clocks you run. It is experimental, we have only tried it on one RTX 5070 Ti, and it can cause the same trouble on a card without the headroom. To turn it off, set `set "POWERSAVE="` in the same file. 15 leaves some headroom. Want fewer watts? `set "POWERSAVE=20"` goes to 20 mV, the most Lite allows: about 3 W less than 15 on our card. It runs fine at 20, but it is closer to the 25 where that card crashed. Everything else is explained in `README-LITE.txt` in the folder.

## Quick start: HiveOS

1. RTX 50 cards need NVIDIA driver 570 or newer with the **open** kernel modules: `nvidia-driver-update --open --force 580.173.02`, then reboot.
2. Make a flight sheet: Coin PRL, Miner = **Custom**, miner name `rulminer`, hash algorithm `pearlhash`, wallet and worker template `%WAL%`, your pool URL, and this installation URL:

   `https://github.com/RulMinerdev/RulMiner/releases/download/v3.5.0/rulminer-3.5.0.tar.gz`
3. **Before the miner starts for the first time**, set your clocks and fans in HiveOS's OC profile. RulMiner does not change them on Linux. Don't start with the numbers in the table below. A careful start for an RTX 5060 Ti is core lock 3100, offset +450, memory lock 810, fans 75%; start lower on other models. To change the memory lock later, stop the miner first: changing it while a card mines has crashed the driver on our cards.

Full steps are on the [3.5.0 release page](https://github.com/RulMinerdev/RulMiner/releases/tag/v3.5.0) and in the README inside the archive. Tested on one HiveOS rig (5x RTX 5060 Ti). Other Linux systems are untested.

## Why RulMiner

- **0.5% dev fee.** You mine 3 hours 19 minutes, then 1 minute goes to the developer, on the pool you are mining on. The window shows when it starts and ends. A fee minute that can't run is skipped and never made up later.
- **Your own tuning** (Windows). One TUNE line per card: offset, core lock, memory lock, fan, power limit. No Afterburner needed. Cards go back to stock when you close the window.
- **Automatic tuning, if you want it** (Windows, off by default). For the RTX 5060, 5060 Ti and 5070 Ti: `set "AUTOTUNE=1"`. If a card has trouble, it goes a step lower and remembers it.
- **Keeps running.** It restarts itself after a crash or a frozen card (up to 3 times), and moves to your backup pools if your pool goes down.
- **Watches the heat.** A card at 80 °C pauses and mines again once it is 10 °C cooler. The other cards keep going.
- **Prepared for Pearl's FP8 fork, not yet tested on a real FP8 pool.** When your pool sends its first FP8 job, RulMiner is built to switch by itself. A low memory lock makes FP8 slower: on Windows, close Lite and start it again after the switch; on HiveOS, stop the miner, clear the memory lock in your OC profile, then start it again. The pools have not published the FP8 format yet.
- **Stats for your own tools.** An optional JSON page on your own PC, without your wallet in it.

## Speeds on our own cards

Windows, RulMiner Lite 3.6.0, HeroMiners, tuned clocks, 75-80% fans. Speed and power as the miner and the cards report them.

| Card | Speed | Card power | Settings |
|---|---|---|---|
| RTX 5070 Ti | 213.1 TH/s | 232 W | lock 3000, +475, memory 810 |
| RTX 5060 Ti | around 115 TH/s, depending on your clocks | 129-156 W | lock 3130, +475, memory 7001 |
| RTX 5060 | 95.3 TH/s | 131 W | lock 3130, +475, memory 7001 |

On 3.5.0 the same RTX 5070 Ti made 212.5 TH/s at 242 W, at the same clocks. Yours depends on the card, the clocks and the cooling, and not every card can hold +475. More in **[BENCHMARKS.md](BENCHMARKS.md)**.

## New in 3.6.0 (Windows)

- RTX 5070 Ti: less power and a little faster at the same clocks. RTX 5060 and 5060 Ti: a little faster.
- Automatic tuning, optional, off by default.
- Power save (experimental) for the RTX 5070, 5070 Ti, 5080 and 5090: a second voltage runs 15 mV lower, on by default. We have only tried it on one RTX 5070 Ti. To turn it off: `set "POWERSAVE="`.
- Shares are sent the moment they are found.
- About how much your cards earn per day, on screen.

Older versions: see the [release list](../../releases).

## FAQ

**Windows says "Windows protected your PC".** RulMiner has no paid Windows certificate yet. If you downloaded it from this page, click **More info**, then **Run anyway**.

**My antivirus flags it.** Some versions were flagged by Microsoft Defender as "Bearfoos.A!ml", a machine-learning guess that can hit unsigned mining programs. Download only from this page and compare the zip's SHA-256 with the one on the release page before you decide to allow it. To see your zip's SHA-256, open PowerShell in its folder and run `Get-FileHash .\RulMiner-Lite-3.6.0.zip`.

**Why does it ask for administrator?** To set clocks, fans, the power limit and voltage. Without tuning and power save, mining does not need it. `Start-with-Windows.bat` (optional) also asks once.

**What does it connect to?** (Windows Lite)
- Your pool, and your backup servers if you set them. In the fee minute it opens a second connection to that same pool.
- GitHub, to see if a newer version is out. Lite tells you, but never installs anything by itself.
- Coinbase (CoinGecko as backup) for Pearl's price and WhatToMine for Pearl's block reward and difficulty.
- Your pool's own stats page, for your worker's numbers. It uses your wallet or account name, which that pool already has.

Apart from your pool, none of them get your wallet. To turn off everything except your pool, add these two lines under the API line: `set "RULMINER_OFFLINE=1"` (price and stats pages) and `set "RULMINER_NO_UPDATE_CHECK=1"` (GitHub).

**Which cards work?** NVIDIA RTX 50-series only. No AMD, no older NVIDIA cards. We tested the RTX 5060, 5060 Ti and 5070 Ti.

**Can I leave a card out?** Yes. Put its number on the EXCLUDE line of `RulMiner-Lite.bat`.

**Will HiveOS get 3.6.0?** Not yet. HiveOS and Linux stay on 3.5.0 for now.

**What happened to the full app with the dashboard?** Its last version is 3.3.5. New versions are Windows Lite and HiveOS / Linux.

## License

RulMiner is free to use under the terms in `LICENSE.txt` (no modified or redistributed builds). Third-party notices are in `THIRD-PARTY-LICENSES.txt`. Both files are in every download.
