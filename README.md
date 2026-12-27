# EXECUTIVE STRIKE

> **Q3 Reorganization — Night Shift.**
> You are a giant, sentient, hyper-glossy obsidian bowling ball. Ten employees in tailored charcoal suits are working late. Make it their last Q3.

A complete, self-contained, single-file **HTML5 3D physics game** — inverted horror meets weird bowling. No build step, no assets, no dependencies to install. One `index.html` file.

## 🎮 Play

Open `index.html` in any modern browser (double-click works — everything loads from CDN), or serve the folder:

```bash
python -m http.server 8377
# → http://localhost:8377
```

Click **CLOCK IN**, then:

| Key | Action |
|---|---|
| `A` / `D` or `←` / `→` | Steer / apply lateral spin (hook the ball) |
| `W` or `Space` (hold) | Charge launch power — watch the diegetic floor arrow |
| Release `W` / `Space` | Throw, then steer mid-roll |
| `R` | Reset frame |

## 🕹️ The Game

- **You** are an obsidian bowling ball with three glowing crimson finger-holes and a built-in red point light, rolling down a 60-meter brutalist corporate corridor after hours.
- **Targets:** 10 human-sized bowling pins in charcoal suits, red silk ties, googly eyes, and swinging briefcases — arranged in a classic 1-2-3-4 triangle at the end of the lane.
- **Panic AI:** the moment your ball crosses mid-hall, the pins notice you. They waddle, flail, sprint for cover behind cubicles, and widen their googly eyes — right up until you obliterate them.
- **Ragdoll physics:** hard hits disable their upright spring torque and they flop with exaggerated top-heavy ragdoll physics, scattering briefcases and fluttering papers.
- **Destructible office:** cubicles, water coolers, potted plants, and filing cabinets are all rigid bodies. Missed shots still make an impact report.
- **Slow-mo:** knock 3+ pins airborne at once and time dilates to 0.25x with a camera dolly for 1.2 seconds.
- **Scoring:** 10 frames. STRIKE / SPARE / DOWNSIZED banners, CRT scanlines, and a running downsized count.

## 🎨 Atmosphere (all procedural, zero assets)

- Flickering fluorescent tubes with randomized stutter, long dramatic shadows, wet polished linoleum reflections
- Thick dark-green `FogExp2` shrouding the far end of the hallway
- **Web Audio API sound, fully synthesized:** velocity-scaled low-pass rolling rumble, eerie 100 Hz fluorescent hum, distant elevator dings, frantic panicked footsteps, hollow wooden *CRACK* on impact, and ragdoll thuds

## 🛠️ Tech

- [Three.js r128](https://threejs.org/) (ES module via CDN import map)
- [cannon-es 0.20](https://pmndrs.github.io/cannon-es/) (ES module via CDN import map)
- Everything else — geometry, materials, audio, HUD — is 100% procedural in one file
- Lathe-turned pin bodies, composite suit meshes, fixed-timestep physics with hit-stop time dilation

## 📄 License

Do whatever you want. No HR complaints will be filed.
