<p align="center">
  <img src="assets/screen.png" alt="Reel 30 on the MPC: two aluminium reels turning, the VU meters, the tape counter and the red 800 panel" width="900">
</p>

<h1 align="center">REEL 30</h1>

<p align="center">
  <b>A studio tape machine for the MPC.</b><br>
  Three machines, three speeds, three tapes, bias, wow and flutter, real tape hiss.<br>
  <sub>by <b>MANI DEÏZ</b></sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/MPC-standalone-ffba48?style=for-the-badge&labelColor=1e1e1e" alt="Standalone MPC">
  <img src="https://img.shields.io/badge/MPC%20OS-3.10.1%2B-ffba48?style=for-the-badge&labelColor=1e1e1e" alt="MPC OS 3.10.1 or later">
  <img src="https://img.shields.io/badge/insert-effect-ffba48?style=for-the-badge&labelColor=1e1e1e" alt="Insert effect">
  <img src="https://img.shields.io/badge/price-free-c43024?style=for-the-badge&labelColor=1e1e1e" alt="Free">
</p>

<p align="center">
  <a href="download/Reel-30.zip"><b>⬇&nbsp; DOWNLOAD</b></a>
  &nbsp;·&nbsp;
  <a href="#install">Install</a>
  &nbsp;·&nbsp;
  <a href="https://manideiz.com/plugins/reel-30/">Website</a>
  &nbsp;·&nbsp;
  <a href="#controls">Controls</a>
  &nbsp;·&nbsp;
  <a href="#presets">Presets</a>
</p>

---

## What it does

Put **Reel 30** as an insert on your drums, your bass, a bus or the master: your sound goes through
the whole chain of a two-track studio recorder, not just a saturation.

The record EQ, the magnetic tape itself (a real hysteresis model: the tape squeezes the peaks,
adds odd harmonics and rounds the top when you hit it hard), the transport (wow and flutter),
the playback head (the head bump in the lows, the loss in the highs), the play EQ and the hiss of the tape.
Everything runs four times oversampled, so pushing it does not fold harsh sounds back into the highs.

It is aligned for the MPC: drum samples peak at 0 dBFS, so at Input 0 a drum track goes on tape with its
attacks intact. Turn **Input** up for more tape: +6 for glue, +12 and more to smash it.

| | |
|---|---|
| **3 machines** | **102**: a clean two-track mastering machine. **800**: a fat studio multitrack with its output transformer. **Devox**: a darker, wobblier semi-pro deck. Each panel has its colour: gold, red, grey. |
| **3 speeds** | 7.5 ips (warm, dark, big lows), 15 ips (the studio classic), 30 ips (open, tight, mastering). |
| **3 tapes** | Vintage, Classic and Hot: how soon the tape saturates. |
| **Bias** | Under-bias for grit and a brighter top, over-bias for a softer, cleaner sound. |
| **Real hiss** | The hiss of each machine at each speed. With HISS on *On Play* it only runs while the MPC plays. |
| **The real look** | The reels turn and the tape counter runs while the MPC plays, the REC and PLAY lamps light up, two VU meters. |
| **No clicks** | Every knob and switch moves smoothly, even while playing. |

## Controls

| Control | What it does |
|---|---|
| **Input** | how hard the tape is hit (the VU meters read it) |
| **Machine** | 102, 800, Devox |
| **Speed** | 7.5, 15, 30 ips |
| **Tape** | Vintage, Classic, Hot |
| **EQ** | NAB or IEC (AES at 30 ips) |
| **Cal** | 185, 250, 320, 355 nWb/m: the hotter, the sooner it saturates and the lower the hiss |
| **Bias** | under, calibrated, over |
| **Wow, Flutter** | 20 = the machine's own spec, shown as the real speed deviation; more for lo-fi |
| **Noise** | Off, Real, or more and less hiss |
| **Hiss** | Always, or On Play: the hiss starts and stops with the transport of the MPC |
| **Mix** | dry and tape together, time-aligned |
| **Auto Gain** | turning Input up changes the colour, not the loudness |
| **Output** | the level out |

## Presets

14 presets: 15 ips Master, 30 ips Mastering, 800 Drum Bus, 800 Smash, Hot Kick & Bass, Glue 30,
Devox 7.5 Warm, Dusty 7.5, Under-Bias Grit, Wobbly Lofi, Clean Print, Parallel Tape, Vocal Sheen, Boom Bap Bus.

## Install

**The easy way:** with the [MANI DEÏZ Hub](https://github.com/ManiDeiz/Hub), touch INSTALL on Reel 30.

**By hand:**

1. Download **[Reel-30.zip](download/Reel-30.zip)** and unzip it.
2. Put your SD card or USB drive in the computer (or put the MPC in Controller mode).
3. At the root of the drive, open the folder `VST2 Plugins` (create it if it is not there, with exactly that name).
4. Copy into it the folder found inside `VST2 Plugins` in the zip. Do not rename it.
5. On the MPC: **Preferences**, scroll the list on the left down to **Enhancements (Beta)**, switch on
   *Enable Enhancements* and *External Plugin Support*. Restart the MPC.
6. Reel 30 is in the insert effects, under **MANI DEÏZ**.

Made on an MPC Live III (MPC OS 3.10.1). The zip also holds the build for the older MPCs (Live, Live II,
One, One+, X, X SE, Key 37, Key 61, Force): not tried yet, tell me how it goes.

## More free MPC plugins

Reel 30 is one of the free plugins by Mani Deïz for the standalone Akai MPC (MPC Live III, XL, Live II, One, X, Key 37 / 61, Force). Its page: **[manideiz.com/plugins/reel-30](https://manideiz.com/plugins/reel-30/)** · all of them: **[manideiz.com/plugins](https://manideiz.com/plugins/)**, installed right from the MPC with the free Hub.

## Found a bug?

Write to **manideiz.plugins@proton.me** with your MPC model, its MPC OS version and what you did.

## Rights

Reel 30 is free to use, for any music, commercial or not. It is not open source: see [LICENSE](LICENSE).
