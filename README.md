# Stratos

**Live atmosphere, lighting, colour, weather, graphics and AutoFPS control for Microsoft Flight Simulator 2024.**
Every change applies while you fly. No sim restart, no reloading the flight, no ReShade, nothing installed into the sim's folder.

Made by **EFriseer** - [efriseer-games.org](https://efriseer-games.org)

![Presets](images/app-preview-07-presets.png)

## Download

Also on **[Flightsim.to](https://flightsim.to/addon/118853/stratos-the-all-in-one-solution)**. Here, open **[Releases](https://github.com/EFriseer/Stratos/releases/latest)** and pick one:

| File | What it is |
|---|---|
| `Stratos_1.3.1_x64-setup.zip` | **Installer** (zipped). Start menu shortcut, uninstaller, updates itself. |
| `Stratos_1.3.1_portable.zip` | **Portable.** Extract anywhere and run `Stratos.exe`. Nothing is installed. |

## Features

- **Post Processing:** exposure, contrast, highlights, shadows, midtones, warmth, tint, saturation, vibrance, split toning, sharpen, local contrast, vignette. Hold **B** to compare with the untouched sim.
- **Atmosphere:** Rayleigh and Mie scattering, sun halo, atmosphere depth, ozone, sky and haze colours, sun intensity and colour temperature.
- **Clouds:** cloud brightness, tint and saturation, cirrus coverage and altitude, buoyancy, and a multiplier for the sim's own fog.
- **Lights:** runway and approach lights, floodlight pools, pole and building glow, city and town lights.
- **Weather & Time:** sun path with golden and blue hour, date and time, or Stratos weather: three cloud layers, four wind layers with gusts, temperature, pressure, precipitation, lightning, snow depth, added fog (visibility and top) and puddles.
- **Auto Atmosphere:** Auto fog, Auto haze and Auto puddles follow the visibility and recent weather of a METAR (aviationweather.gov or VATSIM) or of the sim, each with its own multiplier sliders, and a weather report card.
- **AutoFPS:** holds your target frame rate by lowering and raising Terrain and Objects level of detail and, if you want, volumetric clouds, traffic, people, fauna, grass, plants, rocks, trees and buildings, in a priority order you drag. Separate targets and limits for ground, low and high altitude.
- **Graphics:** the sim's own settings (DLSS, FSR, frame generation, Reflex, V-Sync, level of detail, shadows, clouds, auto-exposure bias and more) from outside the sim.
- **Presets:** 11 looks, your own, and a choice of which parts each one keeps (Post Processing, Atmosphere, Clouds, Lights, Weather, Auto Atmosphere, AutoFPS, Graphics). Export weather to the sim's weather list.
- **Home page and overlay:** one page with your preset, the automatic features, the weather report and the connection. A frame counter (FPS, frame time, 1% and 0.1% lows, GPU time and load, TLOD and OLOD) plus live panels for AutoFPS and Auto Atmosphere, drawn over the sim.
- **Screenshots:** one key (Ctrl+Shift+S, works inside the sim) saves a clean PNG or JPG.
- **Updates itself** from GitHub, with your yes.

![Home](images/app-preview-00-home.png)
![Auto Atmosphere](images/app-preview-10-auto-atmosphere.png)
![AutoFPS](images/app-preview-05-autolod.png)

## Videos

Clips from earlier builds. The previews are shortened; the full videos are in the [`videos`](videos) folder.

**Overview** ([full video](videos/hero-web.mp4))

![Overview](images/video-hero.gif)

**Weather presets** ([full video](videos/feature-weather-presets-web.mp4))

![Weather presets](images/video-feature-weather-presets.gif)

## Requirements

- Windows 10 or 11, 64-bit
- Microsoft Flight Simulator 2024 (Steam), DirectX 12
- If the sim runs as administrator, run Stratos as administrator too

## Quick start

1. Extract `Stratos_1.3.1_x64-setup.zip` and run the installer (no administrator rights). Windows may show "Windows protected your PC" because the installer is not signed with a paid certificate: click "More info", then "Run anyway". Or use the portable zip: extract the whole folder somewhere you can write to (not Program Files, not the sim's folder) and run `Stratos.exe`.
2. Start Stratos **before** the sim (Clouds, Lights and Fog need that; Settings > "Attach as soon as the sim starts" does it for you), load into a flight and wait about ten seconds. Stratos connects by itself.
3. Move a slider or pick a preset.

Details on every change are in the [release notes](https://github.com/EFriseer/Stratos/releases/latest).

## Please read

Stratos has been tested **only on the author's own PC and configuration**. It may not work for you, may look different, or may break after a sim update. Use it at your own risk. See `LICENSE.txt`.

## Support

Join the **[Discord](https://discord.gg/uVhwXbFJGJ)** for help, questions and ideas. Please attach `stratos-app.log` and `stratos-core.log` (in the Stratos folder) and tell me your GPU, driver version and what you were doing.
