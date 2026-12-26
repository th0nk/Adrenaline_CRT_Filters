# Adrenaline CRT Filters (PS Vita)

A fork of [isage/Adrenaline](https://github.com/isage/Adrenaline) that adds CRT screen filters for PSP and PS1 games.

## Filters

Select them in the Adrenaline menu under **Settings > Graphics Filtering**.

| Filter | What it does | Performance impact |
|---|---|---|
| **CRT Lite** | Scanlines with simple horizontal smoothing. Needs **Smooth Graphics** enabled. | Low |
| **CRT Full** | Scanlines with cubic horizontal filtering. | Medium |
| **Hyllian Lite** | Two-pass port of CRT-Hyllian: cubic filter with anti-ringing, color-dependent beam, gamma and magenta/green mask. | High |
| **Hyllian Lite Color** | Hyllian Lite with more saturation and a warmer tone. | High, about the same as Hyllian Lite |
| **Hyllian Lite Glow** | Hyllian Lite with a soft horizontal glow. | High, above Hyllian Lite |
| **Hyllian Lite Both** | Hyllian Lite with both color grading and glow. | Highest of all presets |

The Color and Glow extras are lightweight approximations, not the LUT and glow passes of the original CRT-Hyllian presets.

## Screenshots

Captured on the Vita at 960x544. Click an image to see it at full size: scaling it down changes the apparent colors of the magenta/green mask.

### Final Fantasy VII (PS1)

**Bilinear**

![Final Fantasy VII (PS1) with Bilinear](screenshots/ff7_bilinear.png)

**CRT Full**

![Final Fantasy VII (PS1) with CRT Full](screenshots/ff7_crtfull.png)

**Hyllian Lite**

![Final Fantasy VII (PS1) with Hyllian Lite](screenshots/ff7_hyllian.png)

### Persona (PS1)

**Bilinear**

![Persona (PS1) with Bilinear](screenshots/p1_bilinear.png)

**CRT Full**

![Persona (PS1) with CRT Full](screenshots/p1_crtfull.png)

**Hyllian Lite**

![Persona (PS1) with Hyllian Lite](screenshots/p1_hyllian.png)

### Persona 3 Portable (PSP)

**Bilinear**

![Persona 3 Portable (PSP) with Bilinear](screenshots/p3_bilinear.png)

**CRT Full**

![Persona 3 Portable (PSP) with CRT Full](screenshots/p3_crtfull.png)

**Hyllian Lite**

![Persona 3 Portable (PSP) with Hyllian Lite](screenshots/p3_hyllian.png)

## Known issues

- Based on the Adrenaline **8.1.0 development** branch, so expect possible instability.
- The Hyllian Lite presets may still show some slight screen tearing in some areas, more so with **Both**.
- Minimizing to the Vita home screen may stutter and visual artifacts with the heavier filters.
- Minor visual artifacts may appear when resuming with CRT filters.
- PS1 scanlines in all CRT filters are tuned for **Screen Scale Y = 1.265** (PS1). Other values may look uneven.
- Tested on a single OLED PS Vita.

## Install

You need a PS Vita that already runs Adrenaline 8. **Back up** `ux0:app/PSPEMUCFW/sce_module` first.

1. Download the `.zip` from the Releases page.
2. Extract it to `ux0:app/PSPEMUCFW/sce_module` .
3. Reboot the Vita.



## Shader sources

The Cg sources are in [`shaders/`](../shaders). The compiled binaries are embedded in `user/includes/`. They were compiled on the Vita with `libshacccg.suprx`, so editing a `.cg` file does not change the build until it is compiled again.

## Credits and license

- [Adrenaline](https://github.com/isage/Adrenaline) by TheFloW, isage and contributors (GPL-3.0).
- [CRT-Hyllian](https://github.com/libretro/slang-shaders) by Hyllian (MIT, notice kept in the shader sources).
- Filters developed with AI assistance (Claude).

For the original project documentation, see [readme.md](../readme.md).
