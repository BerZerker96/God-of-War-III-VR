<div align="center">

<img width="2064" height="1152" alt="gow3" src="https://github.com/user-attachments/assets/5fa21f4f-e220-4de2-979c-5674d2090e4e" />



# ⚔️ GOW3VR — God of War III in VR

**Native stereo VR for God of War III on the SpartanPort PC recomp**

![version](https://img.shields.io/badge/version-0.1.60--alpha-8b0000) ![stereo](https://img.shields.io/badge/stereo-native%20Vulkan%20multiview-b8860b) ![xr](https://img.shields.io/badge/OpenXR-SteamVR%20%7C%20Quest%20%7C%20Pimax%20%7C%20VDXR%20%7C%20WMR-555)

</div>

> [!IMPORTANT]
> **Made for this SpartanPort build:**
> [**SpartanPort windows-v3.2.1-issue1422-test1**](https://github.com/FelipePrado0/SpartanPort/releases/tag/windows-v3.2.1-issue1422-test1).
> Install it first and make sure the game runs flat.


⚠️⚠️⚠️⚠️⚠️⚠️Made for game version CUSA01623 v01.02⚠️⚠️⚠️⚠️⚠️
      
        🚫🚫🚫🚫turn off TAA and Multi sampiling🚫🚫🚫🚫🚫
        ⚠️⚠️Set render resloution in the Performance tab to 4k to fix memory allocation ⚠️⚠️
---
<img width="5104" height="2658" alt="gow3" src="https://github.com/user-attachments/assets/824fd59b-30d3-4a65-b1af-b207f22e2481" />



## 🔱 Features

- 👁️ **Native stereo.** The renderer draws both eyes of every frame in one pass (Vulkan multiview), so you get real depth at full frame rate.
- 🎯 **6DoF head tracking** at your headset's own resolution and field of view. The game's culling is widened to match your view.
- 🎥 **Three cameras:** the game's own camera, over the shoulder, and first person at Kratos's eyes with a level horizon.
- 🗡️ **Head aim (optional):** Kratos turns to face where you look.
- 🖼️ **HUD and menus** sit at a comfortable depth. Videos and menus switch to a big virtual screen.
- 🧿 **VR panel in the headset** holds every setting, including SpartanPort's cheats and Automatic QTEs.
- 🧭 **Head-tracked mono** is also available, switched with `F7`.

---

## 🧰 Requirements

- God of War III running in [SpartanPort windows-v3.2.1-issue1422-test1](https://github.com/FelipePrado0/SpartanPort/releases/tag/windows-v3.2.1-issue1422-test1)
- A PC VR headset with an OpenXR runtime (SteamVR, Quest Link, Virtual Desktop, Pimax, WMR)
- A Vulkan GPU from NVIDIA, AMD or Intel

---

## 📦 Install

1. **Back up** SpartanPort's `bin` folder (the one with `spartanport-probe.exe`).
2. **Copy** everything in this zip's `bin` folder into SpartanPort's `bin` folder, and overwrite when asked.
   - If you are updating and want to keep your settings, skip `gow3vr_config.txt`.
   - If an old `dxgi.dll` from an earlier GOW3VR is there, delete it.
3. **In SpartanPort's launcher:**
   - Set **Performance → GPU data → Game multisampling** to **Off**.
   - Set **Frame limit** to **Unlimited**.
   -   ⚠️⚠️Set render resloution in the Performance tab to 4k to fix memory allocation ⚠️⚠️
   -   - Delete `user\cache` once after each GOW3VR update.
4. **Play.** Start your VR software first, then SpartanPort. The first start builds the shaders once.

**Check it works:** `bin\GOW3VR\gow3vr.log` should say `native stereo: on`.

**Uninstall:** restore your backup of `bin`, then delete `user\cache`.

---

## 🎮 Hotkeys

You can rebind any of these, or add more, on the VR panel's **Hotkeys** tab.

### Bound by default

| Keyboard | Gamepad | Action |
|:---:|:---:|---|
| `F2` | hold `R3` (0.5 s) | VR panel open / close |
| `F3` | – | Recenter the view |
| `F7` | – | Native stereo ↔ head-tracked mono |
| `End` | hold `D-pad ↓` (0.5 s) | Cycle camera: game → over the shoulder → first person |
| `F1` | – | First person on / off |
| `F6` | – | Flat virtual screen on / off |
| `Page Up` / `Page Down` | – | Game speed + / − |
| `Delete` | – | Screenshot (left eye, PNG) |
| `F11` | – | Capture a frame for a bug report (SpartanPort's `user\captures`) |

A quick click of `R3` or tap of `D-pad ↓` still goes to the game. Only a hold triggers the mod.

### In the over-the-shoulder and first-person cameras


| Input | Action |
|---|---|
| Right stick ← → | Turn |
| Right stick ↑ ↓ | Raise / lower the camera (over the shoulder only). In first person it does nothing while **Level first person** is on. |
| `L1` + right stick | Roll / evade, in the direction you push |

### Not bound by default

You can bind these on the Hotkeys tab:

| Group | Actions |
|---|---|
| Camera | Cycle head aim · Recenter the modern camera · Cycle horizon |
| Stereo | Swap eyes · World scale + / − · Eye distance + / − |
| HUD and graphics | HUD on / off · HUD size + / − · Sharpening + / − · Cycle foveated rendering · Cycle what the monitor shows |
| Game speed | Normal speed |

---

## 🛠️ Useful settings

All settings are in the VR panel and in `bin\gow3vr_config.txt`.

| Setting | Default | What it does |
|---|:---:|---|
| `vr_mode` | `native` | `native` = native stereo, `head` = head-tracked mono |
| `render_scale` | `1.00` | VR resolution (1.00 full … 0.35 ultra performance). Takes effect on the next start. |
| `camera_mode` | `game` | `game` / `modern` / `first_person` |
| `fp_level` | `true` | First person stays level at Kratos's eyes |
| `head_aim` | `off` | `rotate` = Kratos turns where you look |
| `world_scale` | `1.00` | Higher = the world looks smaller |
| `ui_scale` | `0.36` | HUD size |
| `save_ui_scale` | `0.5` | Size of SpartanPort's save / load menu (HUD tab) |
| `draw_distance` | `1.0` | × the level's own far clip (Advanced tab) |
| `reflect_fix` | `true` | Water and floor reflections follow your head (Advanced tab) |
| `orbit_speed` | `240` | Right stick turn speed (° / s) |
| `game_speed` | `1.00` | Game speed |

---

## ❓ Troubleshooting

| Problem | Fix |
|---|---|
| No picture in the headset | Start your VR software first and make it the active OpenXR runtime. |
| Broken 3D or flashing meshes | Set Game multisampling to **Off**, then delete `user\cache`. |
| Heavy stutter, freezes and white flashes after an update | The stored pipelines were refused by the driver and compiled while playing. Close the game, delete `user\cache\CUSA01623_mv10`, start again and wait out the preparation on the loading screen. |
| Lit surfaces flicker in a hatch pattern in stereo | Check `spartanport_last_run.log` for "shadow mask shader ... taken off" lines. None: the fix did not apply, send the log. Lines there but still flickering: toggle **Shadows per eye** (View tab) at the spot and send both logs. |
| A level part vanishes as you walk in first person / modern camera | Trigger volumes switch parts off behind the game's camera. With Advanced > **Level parts hidden by triggers** = `auto`, each pops once, is learned, and stays shown after. If something else pops, send `gow3vr.log` (its `trigger:` and `scenery:` lines). |
| Long shader build on the first start of a new version | The stereo shaders are rebuilt once when their code changes. They are saved, so later starts are quick. |
| Shadows flicker or objects pop in at the screen's edges | A SpartanPort bug that also happens on a flat screen ([#1107](https://github.com/FelipePrado0/SpartanPort/issues/1107)). The headset's wider view shows more of the edges. |
| Log says `native stereo: not installed` | The zip's `spartanport-probe.exe` was not copied into `bin`. |
| Judder, or frame rate below the headset's | Lower the VR resolution on the View tab, then restart. |
| Short stutters in a new area | Its shaders are being built. They are saved, so it only happens once. |
| Anything else | Send `bin\GOW3VR\gow3vr.log`, `bin\GOW3VR\xrhost.log` and `bin\GOW3VR\spartanport_last_run.log`. |

---

## 📁 What's in the zip

```
GOW3VR-0.1.60-alpha/
├── bin/                     copy into SpartanPort's bin folder
│   ├── version.dll          the mod
│   ├── gow3vr_config.txt    settings
│   └── spartanport-probe.exe + DLLs   SpartanPort with native stereo
├── source/
│   ├── mod/                 mod source + build script
│   └── spartanport-native/  renderer changes as patches (see source/README.md)
├── docs/
│   └── GOW3VR-VR-Mod-Guide.pdf   92-page guide: making a VR mod for a recompiled game
├── CHANGELOG.md  LICENSE.txt
```

---

## 🙏 Credits

| | |
|---|---|
| 🏛️ [**FelipePrado0 & the SpartanPort team**](https://github.com/FelipePrado0/SpartanPort) | The God of War III PC recomp this mod runs on |
| 🧪 [**shadPS4**](https://github.com/shadps4-emu/shadPS4) | The Vulkan renderer SpartanPort is built on |
| 🌀 **jfbobier (gr2_pc-vr)** | The Vulkan multiview native-stereo approach |
| 🧱 **mark-mon** | VR framework: XrBridge OpenXR host, vrkit panel, proxy loader |
| ⚙️ **GOTGVR** | The framework base this mod builds on |
| 🦴 [**GameBanana GoW3 modders**](https://gamebanana.com/games/26167) | The Kratos model files used to find his head bone for first person |
| 🧩 **Libraries** | MinHook (Tsuda Kageyu), Dear ImGui (Omar Cornut), OpenXR SDK and Vulkan headers (Khronos), Cinzel font (Natanael Gama) |

<sub>God of War is a trademark of Sony Interactive Entertainment. GOW3VR is an unofficial fan mod. It includes no game files and is not affiliated with SpartanPort or Sony. You need your own copy of the game. License: GPL-3.0 (`LICENSE.txt`). The SpartanPort build follows SpartanPort's license (`source/spartanport-native/LICENSE-SpartanPort.txt`).</sub>
