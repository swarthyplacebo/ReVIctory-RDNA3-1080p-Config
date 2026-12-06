# ReVIctory-RDNA3-1080p-Config

> [!CAUTION]
> **DISCLAIMER:**
> - This repository contains **only plain-text configuration files** (`launcher.txt` and `overlay.txt`) and documentation. It contains **no copyrighted game files, binaries, keys, assets, or source modifications**.
> - These settings were tested and verified **only** on **[ReTerryDavis/ReVIctory](https://github.com/ReTerryDavis/ReVIctory)** (`v0.6.0`, commit `a6b5a99`).
> - **Other VIctory branches:** Basic environment flags (`VICTORY_LOD_SCALE`, `VICTORY_THIN_THREADS`, `VICTORY_DSTORAGE_WORKERS`) **may** work on other VIctory forks, **but compatibility is not guaranteed** — newer flags used here (`VICTORY_THIN_SPLIT=1`, `VICTORY_BCPACK_FAST_BC7=1`, `VICTORY_TITLE_QUALITY`, `fsr_version=4`) are specific to `ReTerryDavis/ReVIctory` (`v0.6.0+`), and other forks handle flags like `VICTORY_WAVE32_RELAX=1` differently.

Tuned **Series S (`1920x1080`, FSR 4.1.2 Quality + FSR 3.1.6 Frame Generation)** configuration for **AMD RDNA 3 (16 GB)** GPUs paired with **non-X3D / 12th–13th-gen midrange CPUs** running **[ReTerryDavis/ReVIctory](https://github.com/ReTerryDavis/ReVIctory)**.

Upstream `ReVIctory` benchmarks (`~47 fps`, `~8.6 ms` prep on Series X 4K) were measured on a **Ryzen 9 9950X3D + 64 GB RAM + RX 9070 XT**. On an **i7-12700KF + 32 GB RAM + RX 7800 XT 16 GB**, Series X hits hard CPU/world-budget and VRAM-eviction walls while driving. This config locks in the **highest non-ghosting visual fidelity** and **cleanest frame pacing** we measured on this hardware tier.

---

## Performance & Cutoff Overview

![ReVIctory v0.6.0 Series S vs Series X Measured Driving Profile](assets/series-s-vs-x-comparison.svg)

### Measured Summary (Final Config vs. Alternatives)

| Configuration | Real Driving FPS | With 2× Frame Gen | VRAM / Buffer Behavior | Streaming (`dstorage`) | Verdict |
|---|---|---|---|---|---|
| **Series X (`1440p` Untuned)** | `13.2 – 19.5 fps` | `26 – 39 fps` | `79–81%` VRAM, `417 MB` evictions, `6.5 GB` shared spill | `216–244 MB/s` | Too heavy (`8k–12.8k` draws, `thin 22–35 ms`) |
| **Series X (`1080p` Tuned)** | `7.6 – 25.8 fps` | `15 – 51 fps` | `56–79%` VRAM, up to `1,052 MB` evictions | Up to `1.2 s` stall (untuned) | Unplayable driving CPU spikes (`131–271 ms`) |
| **Series S + `GI=2, Lighting=2`** | `~15.6 fps` | `~31 fps` | `tex 5.54 GB`, `76%` VRAM | `347 MB/s` (`133.7 ms` max) | Heavy FSR 3.1.6 Frame Gen ghosting |
| **Final Series S (`1080p` FSR 4 Quality)** | **`17.4 – 24.5 fps`** | **`35 – 49 fps`** | **`55–70%` VRAM, `buf 2.52 GB`** | **`47.2–110.5 ms` max** | **Locked baseline: 0 freezes, 0 ghosting** |

---

## Tested Hardware & RDNA 3 GPU Peer Guidance

**Tested system:**
- **CPU:** Intel Core i7-12700KF (12C/20T)
- **RAM:** 32 GB DDR4/DDR5
- **GPU:** AMD Radeon RX 7800 XT 16 GB (RDNA 3, Adrenalin `26.6.1`)
- **OS & Build:** Windows 11 Pro · `ReTerryDavis/ReVIctory` `v0.6.0` (`a6b5a99`) · Title `1.0.2.1`

All desktop **Radeon RX 7000 series** cards use **RDNA 3**. Here is how they map to this config:

- **Direct 16 GB peers (closest match to these exact VRAM settings):**
  - **RX 7800 XT (16 GB)** — tested
  - **RX 7900 GRE (16 GB)** — same 16 GB VRAM tier (`85%` cap)
  - **RX 7600 XT (16 GB)** — same 16 GB VRAM tier, lighter GPU core (benefits even more from `1080p` FSR 4 Quality)
- **20–24 GB RDNA 3 cards (still helped by the CPU/streaming tuning):**
  - **RX 7900 XT (20 GB)** and **RX 7900 XTX (24 GB)** — won't hit the same VRAM ceiling, but if paired with a 12th/13th-gen Intel CPU they hit the same Series X CPU/draw-call wall while driving.
- **8–12 GB RDNA 3 cards (CPU/streaming flags apply, VRAM needs trimming):**
  - **RX 7700 XT (12 GB)** and **RX 7600 (8 GB)** — would likely need `textureQuality=1` and `VICTORY_CARD_WINDOWS_MB=1024` instead of `1536` / `2`.

---

## Why These Settings Make Sense (What Worked & What Didn't)

### What Worked
1. **Series S (`series_s=1`) + `1920x1080` + FSR 4.1.2 Quality + FSR 3.1.6 Frame Gen:**
   - Keeps driving base FPS in the `17.4–24.5 fps` (`35–49 fps` FG) range with `0` major freezes.
   - Series S hard-caps its internal memory pools at `1920x1080` (forcing `2560x1440` fails on startup).
2. **`VICTORY_CARD_WINDOWS_MB=1536` + `VICTORY_WINDOWS_BAR_MB=512`:**
   - Dropped `buf` VRAM usage from `~4.06 GB` down to **`~2.52 GB`**, keeping total VRAM at `55–70%` and preventing `379–1,052 MB` eviction storms.
3. **`VICTORY_THIN_SPLIT=1` + `VICTORY_THIN_THREADS=6` + `VICTORY_DSTORAGE_WORKERS=6` + `VICTORY_JOIN_PARTS=8`:**
   - Splits long command lists across thin threads without saturating all CPU cores (`SysCPU` stayed `70–90%` instead of spiking to `97–100%` and causing audio dropouts).
4. **`VICTORY_BCPACK_FAST_BC7=1` (BMI2):**
   - Cut `dstorage` `longest_request` roughly in half (`105–205 ms` → **`47.2–110.5 ms`**) and `queued_with_idle_workers_ms` by 4–5× (`105–272 ms` → **`21–52 ms`**) with `0` staging waits.
5. **`VICTORY_TITLE_QUALITY=textureQuality=2,terrainQuality=1`:**
   - Bumps textures and terrain above Series S defaults without adding temporal-accumulation smearing or dropping base FPS into the ghosting zone.
6. **`VICTORY_LOD_SCALE=0.30`, `VICTORY_SMALL_CULL=3.0`, `VICTORY_VEHICLE_LOD_BIAS=0.65`, `VICTORY_SUBMIT_FRAMES=1`:**
   - Trims distant driving draw calls (`~5.0k–7.6k` draws) and avoids deep GPU submission queues.

### What Didn't Work (Do Not Repeat)
- **`VICTORY_WAVE32_RELAX=1` on upstream `ReVIctory`:** Breaks compute shader translation (`shader does not translate ... stage="compute"`). Only certain older forks had a workaround for it.
- **`Series S` + `textureQuality=3, reflectionQuality=1, terrainQuality=2` at startup:** Triggers `0x80000003` 6 seconds into boot by overflowing Series S fixed startup pools.
- **`Series X` (`computeScratchQuality=0` + `VICTORY_SUBMIT_FRAMES=2`):** Caused an AMD driver timeout (`0x887A0006`, `DXGI_ERROR_DEVICE_HUNG`).
- **`Series X` (even stripped to bare-minimum shadows/trees/tessellation at `56%` VRAM):** Still spiked to `7.6 fps` (`131 ms`) while driving due to Series X's heavier CPU world/traffic simulation budget.
- **`Series S` + `globalIlluminationQuality=2, lightingQuality=2, reflectionQuality=1`:** Pushed `tex` to `5.54 GB`, dropped real FPS to `~15.6 fps`, and caused noticeable FSR 3.1.6 Frame Gen ghosting.

---

## How to Use

1. Install and build **[ReTerryDavis/ReVIctory](https://github.com/ReTerryDavis/ReVIctory)** (`v0.6.0+`) following upstream's README.
2. Close both `victory.exe` and the game completely (the launcher overwrites config files on exit).
3. Back up your existing `%LOCALAPPDATA%\revictory\launcher.txt` and `%LOCALAPPDATA%\revictory\overlay.txt`.
4. Copy `launcher.txt` and `overlay.txt` from this repo into `%LOCALAPPDATA%\revictory\`.
5. Edit line 1 of `launcher.txt` (`exe=...`) to point to your own `game_scarlett_master.exe` path.
6. Launch `victory.exe` → **Warm used** → **LAUNCH**.

---

## Authors & License

- **Authors:** `swarthyplacebo` and **Abby (Antigravity — Gemini 4 Hydrogen)**
- **Upstream Credit:** [ReTerryDavis/ReVIctory](https://github.com/ReTerryDavis/ReVIctory)
- **License:** [MIT License](LICENSE)
