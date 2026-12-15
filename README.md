<p align="center">
  <a href="https://github.com/antomanc/terrarium">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="terrarium/banner-night.png">
      <source media="(prefers-color-scheme: light)" srcset="terrarium/banner-day.png">
      <img alt="My GitHub activity grown as a terrarium" src="terrarium/banner-day.png" width="100%">
    </picture>
  </a>
</p>

<h1 align="center">Antonio Mancini</h1>

<p align="center">
  <strong>Full-stack software engineer — web, mobile &amp; applied AI</strong><br>
  Rome, Italy · I build things that run fast, feel calm, and stay on the device.
</p>

<p align="center">
  <a href="https://www.antomanc.com"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-antomanc.com-1F5C4A?style=flat-square"></a>
  <a href="https://www.linkedin.com/in/antomanc/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-antomanc-0A66C2?style=flat-square"></a>
  <a href="https://x.com/antomanc25"><img alt="X" src="https://img.shields.io/badge/X-@antomanc25-000000?style=flat-square"></a>
  <a href="https://antomanc.github.io/stats"><img alt="Download stats" src="https://img.shields.io/badge/App_downloads-live_stats-9A5B2C?style=flat-square"></a>
</p>

---

## 🆕 Featured — Bit for the Prozis Bit Scale

<table>
<tr>
<td width="62%" valign="top">

### A pocket scale, reverse-engineered — firmware to app

I tore down a cheap Bluetooth pocket scale, documented its hardware, and rebuilt the software around it from scratch:

- **Custom firmware** for the nRF52810 — signed BLE recovery & wireless updates, no SWD needed after day one
- **Native Android app** — Kotlin + Jetpack Compose + Material3, derived from the firmware protocol (not the old app). **1.7 MB APK, ~130 ms cold start, zero tracking**
- Live weight dial with stability tracking, tare, double-click & auto-save into a persistent history
- Full calibration wizard and raw diagnostics straight off the BLE characteristics
- English & Italian, three palettes, light & dark

**[antumanc/prozis-bit-open](https://github.com/antomanc/prozis-bit-open)** — firmware, recovery loader and the app in one repo.
The old Expo app is archived there too, with a redirect.

</td>
<td width="38%" align="center" valign="top">
  <a href="https://github.com/antomanc/prozis-bit-open">
    <img src="assets/bit-dial.jpg" alt="Bit Android app — live weight dial, 247 g stable" width="240">
  </a>
  <br><sub><i>Live dial — 247 g, stable</i></sub>
</td>
</tr>
</table>

---

## 📱 Android apps

Free and open source. No account, no ads, no tracking. Everything on the phone.

| App | What it does | Get it |
|---|---|---|
| **[kateki](https://github.com/antomanc/kateki)** | Calorie & macro tracker — log a meal by text, voice, photo or barcode; the AI splits it into foods against real tables, you stay editable to the gram. Your own AI key. | [APK ↗](https://github.com/antomanc/kateki/releases/latest) |
| **[tameki](https://github.com/antomanc/tameki)** | A calm notebook for expenses & subscriptions. No server, no bank connection — just your data, on your phone. | [APK ↗](https://github.com/antomanc/tameki/releases/latest) · [Play test ↗](https://github.com/antomanc/tameki#install) |
| **[ameki](https://github.com/antomanc/ameki)** | Weather for your home screen — Material You widgets, Open-Meteo forecasts, zero Google services. | [Repo ↗](https://github.com/antomanc/ameki) |
| **[Bit](https://github.com/antomanc/prozis-bit-open/tree/main/android-native)** | Companion for a reverse-engineered BLE pocket scale — see above. | [Repo ↗](https://github.com/antomanc/prozis-bit-open) |

<p align="right"><sub>Download counts: <a href="https://antomanc.github.io/stats">antomanc.github.io/stats</a></sub></p>

---

## 🌐 Web

- **[vegdex](https://vegdex.antomanc.com)** — vegan recipe search by ingredient, meal and cooking time, with shopping lists and offline use. Svelte, TypeScript.
- **[Niche Game](https://nichegame.antomanc.com)** — realtime multiplayer with a server-authoritative state; an LLM validates answers, the rules decide the score.

## 🔧 Hardware & hacks

- **[prozis-bit-open](https://github.com/antomanc/prozis-bit-open)** — nRF52810 firmware, signed BLE recovery, ESP32 SWD bridge, and the native app above.
- **[TrainerBridge](https://github.com/antomanc/TrainerBridge)** — ESP32 firmware so Zwift/MyWhoosh and a Garmin can share one smart trainer. [Install from your browser ↗](https://antomanc.github.io/TrainerBridge/).
- **[scalebridge](https://github.com/antomanc/scalebridge)** — step on a Bluetooth bathroom scale, weight lands in Garmin Connect.
- **[remote-dictation](https://github.com/antomanc/remote-dictation)** — offline push-to-talk dictation for Fire TV.
- **[terrarium](https://github.com/antomanc/terrarium)** — my GitHub work, ray-traced in Bend2 into a growing terrarium with compiler-proven laws. The banner up top grows daily. [Grow yours ↗](https://antomanc.github.io/terrarium/).

---

## 🧭 About

I started programming at 12 — mostly by taking things apart to see how they worked, then building my own versions. I still do exactly that: products, reverse-engineered hardware, firmware, and the occasional ray-traced terrarium.

**Stack:** TypeScript · Kotlin · Rust · Svelte · Jetpack Compose · ESP32/nRF52

<p align="center">
  <a href="https://www.antomanc.com">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/antomanc/">LinkedIn</a> ·
  <a href="https://x.com/antomanc25">X</a> ·
  <a href="https://antomanc.github.io/stats">App stats</a>
</p>
