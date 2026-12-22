<div align="center">
  <img src="launcher/src/kittycar.png" alt="Kittycar cat icon" width="110">
  <h1>Kittycar-RDNA by Xeo</h1>
  <p>A VRAM-optimized Windows D3D12 compatibility layer and launcher tuned for AMD Radeon.</p>
  <p>
    <a href="https://github.com/xeomeoww/Kittycar/releases/download/v0.9.0-kittycar/Kittycar-RDNA-by-Xeo-v0.9.0-Setup.exe"><strong>Download Windows setup</strong></a>
    · <a href="https://github.com/xeomeoww/Kittycar/releases/latest/download/Kittycar-RDNA-by-Xeo-win64.zip">Portable zip</a>
    · <a href="https://github.com/xeomeoww/Kittycar/releases">Release notes</a>
    · <a href="https://github.com/xeomeoww/Kittycar/issues">Report an issue</a>
  </p>
</div>

Kittycar-RDNA by Xeo is a heavily optimized AMD Radeon build based on VODKA-RDNA and LarpCity — engineered for **much lower VRAM usage, sharper roads, smoother pacing, and rock-solid stability** without turning down your graphics settings.

## Why Kittycar-RDNA? (`v0.9.0-kittycar`)

- **~1.4–2.0 GB Lower VRAM:** Custom memory optimization cuts total VRAM dramatically on AMD Radeon GPUs with **zero visual downgrades**.
- **Built on VODKA v0.9.0:** Driving freeze fix, smooth adaptive frame pacing, **Full-detail reflections** option, 19 updated shaders (road headlights, specular color, local shadows), night glass/window/hair flicker fixes, native 16-bit FP16 translation, and built-in Benchmark tab.
- **Series X / High-Ultra Ready:** Even on Series X + High/Ultra settings, VRAM stays **~800 MB–1.4 GB lower** than stock `vodka-rdna` on Medium.
- **Sharper Roads & Distance Clarity:** Restored native texture sharpness with upgraded `16x` anisotropic filtering and farther high-res mip streaming so roads stay crisp into the distance.
- **`F8` Clean VRAM Hotkey:** Press `F8` anytime in-game (best on pause/menus) to purge unused off-screen texture cache and reclaim memory with zero visual loss.
- **Stability First:** Zero OOM stalls, zero refusals, and smoother memory handling for long play sessions.
- **Custom Rebrand:** Dedicated `Kittycar-RDNA by Xeo` launcher, custom cat icon, rebranded `F10` menu & in-game overlay, and matched core/launcher builds.

| RX 6750 XT (12 GB, 1080p) | Stock `vodka-rdna` | **Kittycar-RDNA by Xeo** |
|---|---:|---:|
| **Series S (Medium)** | `9.25–9.85 GB` | **`7.22–7.85 GB`** |
| **Series X (High/Ultra)** | — | **`~8.47 GB`** |
| **Visual Quality** | Baseline | **Identical or sharper** |

## Features

- **Radeon graphics.** Hardware ray tracing, AMD FSR upscaling and optional FSR or XeSS frame generation. FSR 4.1.2 was verified on an RX 6750 XT at 1080p. Available providers depend on your GPU and installed runtimes. With FSR selected, choose **Auto**, **FSR 3.1**, or **FSR 4** in **FSR version** and restart the game. Auto lets the runtime choose. An unavailable selection falls back to its default. The option affects upscaling only. In the launcher log, the FSR context line shows the provider actually running.
- **Direct GPU uploads.** Kittycar tries direct writes on compatible D3D12 devices and falls back to the copy queue. To compare modes, change **Settings → Advanced → Direct GPU uploads** and restart the game.
- **Experimental CPU options.** Leave **Wake idle workers** and **CPU wait polling** off initially. Try one at a time in the same scene and compare frame times. Polling can increase CPU use. Worker wakeups require a recognized game build. Based on [VODKA-RDNA #79](https://github.com/VGLALALA/vodka-rdna/pull/79) from [Revive #106](https://github.com/VictoryX-dev/Revive/pull/106).
- **CPU tuning.** Separate controls for shader compilation and command translation, plus the engine's command recording workers.
- **Keyboard and mouse.** An editable LarpCity-style preset in the Keybinds tab.
- **Radeon profile.** Series S at 1080p with FSR Ultra Quality and dynamic ray-traced shadows on and soft shadows set to High.

## Quick start

1. Download and run [Kittycar-RDNA-by-Xeo-v0.9.0-Setup.exe](https://github.com/xeomeoww/Kittycar/releases/download/v0.9.0-kittycar/Kittycar-RDNA-by-Xeo-v0.9.0-Setup.exe). The installer is unsigned and installs for the current Windows user. For future updates, just click **Check for updates** inside the launcher.
2. Open Kittycar and select your game folder in **Settings → Game & Paths**. If prompted, select **kittycar.exe** beside the launcher.
3. In **Runtimes**, choose **Install All Missing**. Install **Intel XeSS** separately there if you want XeSS frame generation.
4. Choose **Play**. The first launch can spend several minutes compiling shaders. Later launches reuse the cache.

The release page includes the installer checksum. Your configuration, shader cache and saves live under `%APPDATA%\app.kittycar.desktop`. Setup keeps an existing profile. The uninstaller leaves your settings and saves in place.

### Keyboard and mouse update

The latest setup includes the updated launcher. Open **Settings → Keybinds → Use LarpCity-style controls**.

With the game's **Classic** controller scheme, Space sprints, B jumps, Shift crouches and Ctrl reloads. Mouse aim and fire are available. The preset is stored in a separate file, and some actions share a controller button, including crouch and horn.

## Requirements and tuning

- **Windows x64** on an **x86-64-v3 CPU** with AVX2.
- **D3D12 GPU and driver** with Shader Model 6.6, mesh shaders and hardware ray tracing support.
- **Microsoft Edge WebView2** for the launcher and supported game files you supply.

Series S is the included Radeon profile. FSR Ultra Quality trades some render resolution for performance. If you need the default settings again, the [Radeon profile](packaging/Radeon.ini) is included in setup as `Radeon.ini`. Back up your existing `settings.ini` before replacing it under `%APPDATA%\app.kittycar.desktop\data\7952987A`.

In **Settings → Advanced**, start with **Auto** for shader compilation and command translation. The upper limits are 24 and 32 threads respectively, subject to CPU availability. More than eight simultaneous pipeline compilations can cause driver crashes on some Radeon setups. Subrender Workers is a separate pool with five to eight recording slots.

## Known issues and reporting

Black stair-step outlines around foliage against the sky were reproduced at the same intersection in Kittycar and LarpCity on an RX 6750 XT. The artifact persisted with FSR and frame generation off.

For a graphics report, include the Kittycar version, GPU and driver, console profile, resolution, upscaler and frame generation settings. A screenshot and the in-game location make the issue easier to reproduce. Launcher logs are under `%APPDATA%\app.kittycar.desktop\logs`. Review logs for personal paths before posting them.

## Build from source

Use PowerShell 7.3+, Rust 1.98.1 with the x64 MSVC target, Visual Studio 2022 C++ Build Tools, Windows SDK 10.0.26100, Node.js 24 and pnpm 11. Install NSIS 3.11 if you also want the setup executable.

```powershell
./Build.ps1
makensis.exe packaging/Kittycar.nsi
```

The executables are written to the parent directory. The engine uses x86-64-v3 and release LTO. Download updates from Kittycar Releases.

## Credits and license

Kittycar is maintained by **xeo**. Thanks to the VODKA-RDNA, VODKA and LarpCity contributors. See the [upstream credits and changes](notices/Provenance.txt), [GPLv3 license](LICENSE) and [third-party notices](notices). Kittycar is an independent project unaffiliated with the game publisher.
