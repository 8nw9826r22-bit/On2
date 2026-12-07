# SIMFLATTC

Browser driving sim (three.js, no build step). Serve the folder statically (GitHub Pages works) and open `index.html`; add to the iPhone home screen if you like.
Locally: `python3 -m http.server`, then http://localhost:8000.

Controls: W/S throttle/brake, A/D steer, Space handbrake, E/Q shift, M manual/auto, L lights, **N / Shift+N time of day** (dawn -> morning -> noon -> afternoon -> golden hour -> dusk -> night), **P cycles M140i -> M6 GT3 -> Alfa 4C -> Bronco -> 911 RWB**, T traction control, Enter respawn, C next camera (Shift+C previous), R live reflections on/off, V reset chase view.

Touch: steering buttons bottom-left (or TILT), BRAKE/GAS sliders and HANDBRAKE bottom-right, every other control in a 6 x 2 button grid top-right (including ◀ TIME / TIME ▶). The speed / gear panel and the model credit sit top-left.

## Pedals
Keyboard: W/S (or arrows) apply 50 % gas / brake; hold **Shift** for 100 %. Touch: GAS and BRAKE are sliders - press for that amount (bottom 0 %, top 100 %), slide down to ease off, release to stop.

## World
Flat asphalt pad, 3 km x 3 km with walls at the edge: 10 m slabs with faint tar seams, large-scale tarmac variation, painted dashed lines every 60 m (speed reference). Tyre marks and tyre smoke come from each wheel's sliding speed and load. Chase camera: drag to orbit, wheel / pinch to zoom, V or double-click resets; it sits back a little under acceleration, swings out in corners and shakes faintly with speed and wheelspin.

## Lighting
Colour-managed rendering: linear lighting, sRGB output, ACES filmic tone mapping, physically based light units. Seven times of day (N / Shift+N, blended over ~1.6 s): dawn, morning, harsh high noon sun, afternoon (the start), golden hour, a pink / purple dusk with the sun on the horizon, and night (moon, stars, headlights). Sun direction, colour and strength, sky, fog, ambient light, reflections and exposure all follow it. Soft shadows that follow the car (2048 maps; 1024 on touch devices), a contact shadow sized to each car plus one under each tyre, lamp glow sprites (head / tail / brake) that are strongest in the dark, and live reflections (R toggles; off by default on touch devices).

## Physics model (summary)
- 240 Hz fixed step; the picture is interpolated between physics steps (smooth on 90 / 120 / 144 Hz screens).
- Sprung body with heave, roll and pitch on four spring-damper corners plus anti-roll bars and roll-centre heights. Load transfer comes out of this (no filtered formula). `RLD` is the front share of the total lateral load transfer; wheel rates come from the body frequency `WN`, damping from `ZT`, roll stiffness from the roll gradient `RGX`. A wheel that lifts carries no load.
- Tyres: combined-slip curve with a per-car shape (slicks peakier, all-terrains gentler), load sensitivity (friction falls as load rises, cornering stiffness ~ load^0.8), camber from static camber plus body roll (solid rear axle on the Bronco), lateral relaxation length, aligning torque.
- Steering: the lock you get is the front tyres' peak slip angle around the direction the front axle is travelling (full lock at parking speed), so you can always countersteer into a slide; hands off, aligning torque and caster swing the wheels toward the direction of travel. Ackermann geometry.
- Driveline: friction clutch between an integrated engine speed and the driveline (locks / slips by torque, carries engine braking, auto clutch for launches, opens near idle off throttle and when the handbrake is pulled), ignition cut on upshifts and a blip on downshifts, gearbox inertia, drivetrain losses applied both ways, PI traction control on a filtered slip signal, ABS, rear LSD. The auto box uses every gear (the Bronco's 10 speeds) and does not downshift into a gear it would immediately leave.
- Aero: drag, downforce split per car with ride-height (ground-effect) sensitivity and its own pitch moment.

## Cars
The BMW M140i is the default car. The 116d and M4 GT3 were removed in this version.

### 2018 BMW M6 GT3
No working lights yet (L does nothing in this mode). 4.4 l twin-turbo V8, ~585 PS, 1330 kg, RWD, 6-speed sequential, slicks plus downforce, ABS and TC. Checked in the sim: 0-100 km/h 3.6 s, 0-200 km/h 9.1 s, 100-0 km/h 26.9 m, ~1.3-1.4 g. Values are in `MODES.m6` in `index.html`.

### 2014 Alfa Romeo 4C Launch Edition (new)
Loaded the first time you select it (P).

| | Real car (factory / tested) | Sim |
|---|---|---|
| Engine | 1750 TBi I4, 177 kW (240 PS) at 6000 rpm, 350 Nm 2200-4250 rpm, limit 6500 | same curve (plateau a little above 350 Nm, as measured cars make more) |
| Gearbox | Alfa TCT 6-speed dual dry clutch: 4.154 / 2.269 / 1.435 / 0.978 / 0.755 / 0.622, final drive 4.118 | same ratios, 0.12 s shifts, launch control behaviour |
| Chassis | RWD mid-engine, wheelbase 2.380 m, track 1.639 / 1.604 m, 41 / 59 % weight, ~1,025-1,118 kg | 1050 kg, same geometry and distribution |
| Tyres | 205/40 R18 front, 235/35 R19 rear | grip about 1.1 g lateral |
| 0-100 km/h | 4.5 s claimed, about 4.2 s tested | 4.9 s |
| 0-200 km/h | about 17.6 s tested | 16.5 s |
| Quarter mile | about 12.5 s tested | 13.1 s |
| Top speed | 258 km/h | 262 km/h |
| 100-0 km/h | 36 m claimed, about 31 m tested | 33.8 m |
| Lateral grip | 1.1 g claimed, about 1.0 g tested | about 1.0-1.04 g |
| Turning circle | 12.1 m | about 11.6 m (kerb to kerb) |

Every sim figure is within 10 % of the factory claim (0-100 is 17 % slower than the best road test: the launch is now a real clutch slip plus traction control, not an instant engagement). Mass, CdA (0.68 m2), downforce and tyre grip are estimates. All values are in the `MODES.a4c` table in `index.html`. Body paint is Rosso Alfa (the model ships white).

**4C lights** (L = headlights + tail lights, brake pedal = brake lights, `window.A4L.force={head,run,brake}` forces states for testing, set it to `null` afterwards). All light comes from the model's own lamp mesh (`...LightA_Material1`, one mesh, one material). That material is cloned, the original is untouched, and its own base-colour atlas (texture 21, UV0) and emissive texture (texture 22, TEXCOORD_1) are used; a small shader reads texture 22 through UV1 and gates each region:

| Texture 22 region (UV1) | Geometry | Behaviour |
|---|---|---|
| white disc, u>0.55, 0.45<v<0.93 | front bi-halogen projector lens | headlights, warm white |
| small white dot, u>0.8, v<0.22 | 5 LED bullets per side | headlights, cool white |
| outer ring of 20 squares (radius > 0.2 around 0.33,0.33) | rear ring, one quad per LED | running (dim) and brake (bright) |
| inner ring + centre cup (radius < 0.2) | rear ring interior | brake only |
| six white bars, u 0.67-0.80 | number-plate lamps | running |
| UV0 strip at the top of the base atlas | high-mounted brake lamp | brake (faint with running lights) |
| amber arcs | side markers / indicators | not driven, stay dark |

Running, brake and head states are independent. The dark gaps between the LEDs are preserved. The only extra light source is a dim red point light behind the car and the existing ground beam (halogen coloured). Which rear elements belong to the brake function was inferred from the model (the inner ring is dim in the supplied emissive map) and the reference photo (both rings plus the high-mount lamp lit when braking), not from Alfa documentation.

### 2021 Ford Bronco 2-door (new)
Loaded the first time you select it (P). 2.3 l EcoBoost (224 kW / 441 Nm), 10-speed automatic, 4x4 in auto mode (35 % of torque to the front axle), 1961 kg, 255/70 R16-class all-terrain tyres, 2.55 m wheelbase, ~0.75 g skidpad.
Sim vs reference: 0-100 km/h 7.0 s (Car and Driver-style test: 0-60 mph 6.3 s), 100-0 km/h 46.2 m (70-0 mph 197 ft = 47.3 m at 100 km/h), skidpad 0.71 g (0.71 g tested). The auto box now uses all 10 gears (it was stuck in 6); top speed is the 172 km/h governor. The 4x4 is a 35 / 65 centre split with a viscous coupling between the axles (4A). The reference tests were of a First Edition; mass, tyre grip and the 35 % front torque split are estimates.
**Lights** (L: off -> DRL + tail -> headlights; the brake pedal drives brake lights independently of L; `window.BRL.force={drl,head,run,brake}` forces states for testing, set it to `null` afterwards):
| State | Front DRL ring | Main projector | Rear running | Brake |
|---|---|---|---|---|
| Off | off | off | off | off (on when braking) |
| DRL | on | off | on | on when braking |
| Headlights | on | on | on | on when braking |
Only the 20.7 cm circular light-guide ring (DRL) and the projector reflector faces (main) of the front lamp mesh, and the pink C-shaped light-pipe pixels of the rear lamp texture, emit light; housings, lenses, reflectors and reflex strips stay dark. The head state also drives two real spot lights (road beam); the rear adds a faint red spill light. Indicators and reverse lights are not fitted, and the horizontal grille light bars from the reference photo are not separate lit parts in this model.

### 2021 Porsche 911 Rauh-Welt (new, no lights yet)
Custom/modified 964-based widebody, rear engine, RWD, 2-way limited-slip diff, ~500 bhp (peak ~505 bhp at 7000 rpm, 600 Nm at 5000), 1250 kg (38 % front), 6-speed, sticky tyres plus aero kit.
Sim: 0-100 km/h 3.8 s (target 4.0), 100-0 km/h 31.6 m (target 32), about 0.92-0.98 g lateral. Engine, mass and tyre grip are chosen to hit the owner's targets; they are not measured values.
The model file ships oversize (~13 %) and with all four wheels merged into three meshes; the sim scales it to a 2.27 m wheelbase and splits the wheels by position.

### 2017 BMW M140i
Sim: 0-100 km/h 5.4 s (BMW claims 4.8 s for the manual: slower here because the launch is traction-limited), 100-0 km/h 33.2 m, about 0.96-1.0 g lateral, 250 km/h limited, turning circle about 11.2 m (10.9 m real).

## Credits and licences
- BMW M140i model: Ddiaz Design, CC BY 4.0.
- BMW M6 GT3 model: "2018 BMW M6 GT3" by Ddiaz Design, **CC BY-NC-SA 4.0** (non-commercial, share-alike). Do not use it in anything commercial.
- Alfa Romeo 4C model: "2014 Alfa Romeo 4C Launch Edition (MY15)" by Ddiaz Design, **CC BY-NC-SA 4.0** (non-commercial, share-alike). Do not use it in anything commercial.
- Porsche 911 RAUH-Welt [FREE] model: autoNgraphic, CC BY 4.0 (https://sketchfab.com/3d-models/porsche-911-rauh-welt-free-0e1f5e1c0ddc4c3f88b8484461146a79).
- Ford Bronco 2-door model: "2021 Ford Bronco 2-door" by Ddiaz Design, **CC BY-NC-SA 4.0** (non-commercial, share-alike).
