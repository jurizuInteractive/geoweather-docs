# Geo Weather Lite

> This is the README that ships inside the Geo Weather Lite plugin. Paths
> such as `Docs/` refer to the plugin's own folders. The guides in this
> repository's [Docs](../Docs) folder describe the full edition.

Astronomically driven day/night and weather system for Unreal Engine 5.8 —
the free edition of Geo Weather. One world subsystem simulates the
atmosphere; one actor renders it. Everything is coupled: barometric pressure
leads clouds and wind; humidity, dew point and surface temperature drive fog,
frost, wetness and snow; latitude and date drive the sun, the moon and the
seasons.

**Version 1.0.0 — UE 5.8 — code plugin (C++ source included) — requires the
Niagara plugin (engine built-in) — single player.**

## What's included

- Solar model shared by clock and disc: spherical declination, apparent-horizon
  sunrise/sunset (refraction + solar radius), Bennett refraction on the visible
  disc. `GetSolarAltitudeDegrees / GetSolarAzimuthDegrees / GetSolarDeclinationDegrees`.
- Moon with real synodic phases (lit-disc billboard) and a sidereal starfield
  with real naked-eye density that fades under moonlight.
- Volumetric clouds and height fog on physically real light values: 100,000
  lux from the noon sun, 0.1 from a full moon.
- Atmosphere: pressure with tendency, humidity + dew point, feels-like
  (wind chill + Steadman), UV, a 16-wind rose with Perlin gusts.
- **Precipitation**: drizzle, rain and snow, plus blizzards, with
  camera-following GPU Niagara VFX, wind-drift compensation and an under-roof
  occlusion sensor for visuals *and* audio.
- **Altitude-aware snow**: two simulated altitude bands; it can snow and
  accumulate on the peaks while the valley gets rain. Query with
  `GetSnowDepthAtZ / GetSnowDepthAtLocation`; the snow line is published to
  materials as the `SnowLineZ` MPC channel.
- Surface layer: wetness with drying, puddles, dawn dew, ground frost,
  radiation and advection fog, snow with degree-hour melting and rain-on-snow.
- **A fog event**, generated naturally (an anticyclone makes it likelier) or
  forced from the console.
- One **temperate climate**: latitude still moves the sun, the day length and
  the seasons (southern hemisphere included); the climate itself is a fixed
  temperate band.
- **Editor preview** and **Sequencer** time of day.
- Two-layer wind audio and a rain loop that muffles under a roof.
- 26 console commands, an in-game tuning panel (`Weather.Panel`) and 16
  material parameters published every tick.
- A demo map, and demo materials that react to wetness, frost, snow and wind.

### Geo Weather Lite and Geo Weather

Geo Weather Lite is a complete, free product, not a time-limited trial. The
paid **Geo Weather** is built from the same code and adds: thunderstorms with
lightning and distance-delayed thunder, hail, sleet and freezing rain, dust
haze, heat and cold waves, optical sky effects (22° halo, rainbow, aurora,
shooting stars, heat shimmer) and solar and lunar eclipses, seven climate
bands by latitude with custom climate profiles, ENSO/PDO and NAO climate
oscillators, seeded reproducible weather, save-game persistence and a weather
diary, a custom calendar, multiplayer replication and curved worlds.

### Upgrading to Geo Weather

Your work carries over: levels, Blueprints and materials saved with the Lite
open in Geo Weather with the same renderer actors, the same settings and the
same references to the plugin's content. Geo Weather ships redirects
(`Config/DefaultGeoWeather.ini`) that map the Lite's module and content names
to its own; the classes keep the same names.

1. Close the editor.
2. Remove the Lite: delete `Plugins/GeoWeatherLite`, or disable
   **Geo Weather Lite** if it is installed in the engine. Never enable both
   plugins at once.
3. Install and enable **Geo Weather** (in the `.uproject`, the plugin entry
   `"GeoWeatherLite"` becomes `"GeoWeather"`).
4. In your project's `Config/DefaultGame.ini`, rename the section
   `[/Script/GeoWeatherLite.WeatherSubsystem]` to
   `[/Script/GeoWeather.WeatherSubsystem]`. Your values stay valid.
5. C++ projects only: in your `.Build.cs`, `"GeoWeatherLite"` becomes
   `"GeoWeather"` and `"GeoWeatherLiteRendering"` becomes
   `"GeoWeatherRendering"`. Header names and the API do not change.
6. Open the project. Resaving your assets is optional; it makes them store
   the new names.

## Installation

1. Copy `GeoWeatherLite` into your project's `Plugins/` folder.
2. Open the project (accept the compile prompt — C++ source ships with the
   plugin) or build from your IDE.
3. Enable **Geo Weather Lite** in Edit -> Plugins if it is not already enabled.

### Supported engine versions

| Engine | Status |
|---|---|
| **UE 5.8** | Supported. This is the version the plugin is built and tested against; `GeoWeatherLite.uplugin` declares `EngineVersion 5.8.0`. |
| UE 5.4 - 5.7 | Not tested. The plugin ships full C++ source and uses no 5.8-only API that we know of, so it will most likely compile after Unreal rewrites the `.uplugin` version on open — but you are on your own. |
| UE 5.3 and older | Not supported. |

Platforms: **Win64** (`PlatformAllowList` in the `.uplugin`). It is the only
platform the plugin has been built and tested on.

### Content ships pre-generated

Every runtime asset — `M_Moon` and `M_Starfield`, `MPC_Clouds`, the
precipitation materials and systems, the demo materials and the audio loops —
ships pre-built inside the plugin's `Content/` folder. There is nothing to
generate on first run: drop the renderer in a level and press Play. If the
renderer ever finds a piece missing, the startup log names it and states the
fix (`[WeatherRenderer] No ...` lines).

The two Python scripts under `Scripts/` document how the source art was
synthesized (see the AI DISCLOSURE in `LICENSE.txt`); nothing in the plugin
runs them.

## Demo map

Open **Plugins → Geo Weather Lite Content → Demo → Map_GeoWeatherLiteDemo**: a
small dehesa with holm oaks and granite, lit only by the GeoWeatherRenderer.
Select the renderer and change *Weather | Editor Preview* to see each sky
without pressing Play, or press Play to run the simulation. The ground uses
`M_GroundDemo`, so it gets wet, frosted and snowy with the weather. The oak
leaves do not react to wind or snow; `MF_WindBend` and `MF_ApplySnow` show how
to add that to your own foliage.

**The oaks need Nanite Foliage**, which UE 5.8 ships off. Without it they
render leafless, in the editor and packaged. Add to your project's
`Config/DefaultEngine.ini`:

```ini
[/Script/Engine.RendererSettings]
r.Nanite.Foliage=1
```

The first load of the demo map then builds the tree assemblies once (several
minutes), and they stay cached.

## Quick start A — self-contained sky (recommended)

1. Drop a **GeoWeatherRenderer** actor into your level.
2. That's it. With **Create Own Sky** left on (the default) the actor owns
   and drives its own complete rig: sun and moon directional lights, sky
   light, sky atmosphere, volumetric clouds, height fog, wind source, star
   sphere and moon billboard.
3. **Remove or disable any pre-existing sky actors** (Directional Light,
   SkyLight, SkyAtmosphere, VolumetricCloud, ExponentialHeightFog, sky
   spheres) — otherwise you will see two suns and doubled fog. A fresh empty
   level plus the renderer is the cleanest start.
4. The sky already runs in the viewport (see *Editor preview*). Press Play for
   the simulation. `Weather.Panel` opens the live tuning panel.

## Quick start B — integrate with your existing sky

Keep your own lighting setup and let the system drive it:

1. On the renderer actor turn **Create Own Sky** off.
2. Assign your actors in **Details -> Weather|References**:

| Details panel | Drives |
|---|---|
| **Sun Light** | your sun DirectionalLight (position, lux, colour) |
| **Moon Light** | your moon DirectionalLight |
| **Sky Light** | your SkyLight (day/night floor) |
| **Sky Atmosphere** | your SkyAtmosphere actor |
| **Height Fog** | your ExponentialHeightFog (event + radiation fog) |
| **Volumetric Cloud** | your VolumetricCloud actor (coverage MID) |
| **Star Sphere** | your star dome mesh (with `M_Starfield`, an opaque Is Sky material that paints the sky: scale it beyond the clouds, the spawned one has a 1000 km radius) |
| **Moon Billboard** | your moon mesh (tag `LunaBillboard` also works) |
| **Wind Source** | your WindDirectionalSource (foliage / cloth) |

Anything left unassigned is searched for in the level, and skipped if absent.

## Recommended project setting: auto exposure

The renderer drives **physically real light values**. Unreal's default
auto-exposure range is built for non-physical values and cannot span them, so
the renderer's own post process widens the range when your project has not. A
blank project therefore works straight away.

If you tune exposure yourself, enable **Project Settings → Rendering → Default
Settings → "Extend default luminance range in Auto Exposure settings"**, then
restart the editor, so that exposure values in the editor read as EV100. In
your Post Process Volume, keep Metering Mode on *Auto Exposure Histogram* and
leave Min/Max EV100 at a range rather than pinned to one value (a fixed
exposure cannot accommodate a real day-night cycle). The plugin logs a note at
startup if the setting is off.

With Lumen, a bright noon can also show Unreal's red viewport message *"Cached
lighting in Lumen and real-time sky capture lighting is going to be clipped"*.
To cover the full physical range, add
`r.EyeAdaptation.CachedLightingPreExposure=8` under
`[/Script/Engine.RendererSettings]` in `Config/DefaultEngine.ini`.

## Editor preview

The sky works in the level viewport without pressing Play. Select the
`GeoWeatherRenderer` and use **Weather | Editor Preview**: *Preview Hour*,
*Preview Day Of Year* and *Preview Weather*. *Time Of Day Override* wins over
*Preview Hour*, so scrubbing it in Sequencer moves the viewport sky.

- It only touches the sky while it runs: lights, fog and atmosphere get their
  values back when you turn it off, before every save and before Play. Edits
  you make to those components during the preview are kept.
- Sky, light, fog and exposure run the game code. Precipitation particles and
  audio only run in Play.
- With your own sky, a sun that is not **Movable** will not follow the hour.

## Configuration

Simulation defaults are read from **your project's** `Config/DefaultGame.ini`,
section `[/Script/GeoWeatherLite.WeatherSubsystem]` — starting date, site
coordinates, civil-time offset and DST, day length (`DayLengthRealMinutes`:
real minutes per in-game day at speed 1; default 5, clamped 0.5-1440 —
`Weather.Speed` multiplies on top) and the fine physics (lapse rate,
`SeaLevelZ`, `HighSnowBandAltitudeCm` for the high snow band, rain scale).

**That section does not exist until you add it.** Copy the block from
`Config/GeoWeatherLite_DefaultGame.ini` (inside the plugin) into your
project's `Config/DefaultGame.ini`. Its values reproduce the C++ defaults
exactly, so pasting it changes no behaviour — it just makes the simulation
editable without recompiling. Until you do, the plugin runs on the C++
defaults and says so once in the log at startup.

**Factory anchor.** Out of the box the site is latitude 0, longitude 0, UTC,
and a new game starts on day 81 at 12:00 — solar noon with the sun all but
overhead (89.25°): a known-truth sky to calibrate exposure, sky and materials
against before you move the world to its real coordinates with the ini,
`SetSiteCoordinates()` or `Weather.Site`. The equation of time ships disabled
so that anchor holds; enable it for the real analemma drift. The model's
equinox is day 79 (20 March), because the solar geometry includes the
equation of the centre.

Every game starts at that configured day: Geo Weather Lite does not save the
weather. `Weather.Reset [day]` restarts the simulation there (or at the given
day).

The on-screen debug HUD (**Show Debug HUD**, non-Shipping builds only) ships
**off** by default on new renderer actors; enable it per actor in Details →
Weather|Debug when calibrating. Renderer look-and-feel (volumes, intensities,
star brightness, refraction) is per-actor in Details, and most of it is also
live in `Weather.Panel`.

## Console commands (non-Shipping builds)

Time & calendar: `Weather.SetDay` `Weather.SetHour` `Weather.Speed`
`Weather.Date` `Weather.Latitude` `Weather.Site` `Weather.Reset [day]` —
State & info: `Weather.Atmosphere` `Weather.Sensors` — Forcing / testing:
`Weather.Event 0|1` (end / fog) `Weather.Pressure` `Weather.Humidity`
`Weather.Snow` `Weather.Drought` `Weather.ClearSky` `Weather.VFXTest 0|1|2|5`
(normal / rain / snow / no particles) `Weather.DebugPrecipitationVFX 0|1` (logs
why a precipitation curtain is or is not visible) — Look:
`Weather.NightSkyDarkness` `Weather.NightSkyLight` `Weather.NightExposure`
`Weather.TwilightLux` `Weather.TwilightSkyLight` `Weather.StarBrightness`
`Weather.StarTwinkle` `Weather.FogVisibility <m>` `Weather.Panel`.

Overrides stay forced until released (no argument, `0`, or a negative value
depending on the command — each help text says which). Stopping PIE clears
all overrides.

## Blueprint / C++ API highlights

### Modules

The plugin has three C++ modules. Blueprint-only projects need nothing.

| Module | Type | Contains |
|---|---|---|
| `GeoWeatherLite` | Runtime | The simulation: `UWeatherSubsystem`, weather types, the climate profile. Depends only on Core, CoreUObject and Engine. |
| `GeoWeatherLiteRendering` | Runtime | What you see: `AGeoWeatherRenderer` (sun, moon, sky, clouds, fog, precipitation VFX, audio, editor preview) and the live tuning panel. Depends on `GeoWeatherLite` and Niagara. |
| `GeoWeatherLiteTests` | Editor | The automation tests. Not built into packaged games. |

In your `.Build.cs`, add `"GeoWeatherLite"` to use the subsystem and
`"GeoWeatherLiteRendering"` as well if your code includes `WeatherRenderer.h`.

`UWeatherSubsystem` (world subsystem, `GetWorld()->GetSubsystem<UWeatherSubsystem>()`):
time and calendar getters; atmosphere getters (temperature, feels-like,
pressure + tendency, humidity, dew point, UV, wind with gusts) and
`GetAtmosphere()` for all of them in one struct; solar geometry
(`GetSolarAltitudeDegrees(bApparent)`, azimuth, declination, sunrise and
sunset, day phase); precipitation (type, intensity, rate mm/h);
altitude-aware queries (`GetTemperatureAt`, `GetSnowDepthAtZ`,
`GetSnowDepthAtLocation`, `GetSnowLineZ`); the fog event.

Delegates (BlueprintAssignable): `OnNewDay`, `OnSeasonChanged`,
`OnWeatherEventStarted`, `OnWeatherEventEnded`, `OnPrecipitationChanged`.

### MPC channels

Written every tick to `MPC_Clouds` (read with a CollectionParameter node):
`NightFactor`, `CloudCoverage`, `StarBrightness`, `StarTwinkle`,
`WindDirection`, `WindStrength`, `WindGust`, `PrecipitationIntensity`,
`GroundWetness`, `SnowCover`, `SnowLineZ`, `GroundFrost`, `FogDensity`,
`RelativeHumidity`, `ThermalActivity` (convection 0-1) and `LightningFlash`
(always 0 in the Lite; there for materials shared with Geo Weather).

## Performance

GPU time of the weather passes, measured with Geo Weather (same renderer) on
an **NVIDIA GeForce RTX 5070 Ti** at **1920 × 1080**, Development build of a
test project with the demo map, averaged over about 2,000-3,000 frames per
scene with the engine's CSV profiler (`r.GPUCsvStatsEnabled 1`):

| Scene | Weather passes | Whole frame (GPU) |
|---|---|---|
| Clear night | 0.8 ms | 3.4 ms |
| Snow, 98 % cloud | 1.0 ms | 3.9 ms |
| Dense fog | 1.4 ms | 4.2 ms |
| Clear, 13:00 | 1.4 ms | 4.3 ms |
| Rain | 1.6 ms | 4.5 ms |

"Weather passes" adds volumetric clouds (almost all of the variation), sky
atmosphere (~0.2 ms), height and volumetric fog (~0.15-0.2 ms), the sky-light
capture (0.04-0.18 ms) and the precipitation particles with their GPU
simulation (under 0.05 ms). Volumetric clouds dominate, and they cost most
with broken cloud at a low sun. Numbers on other GPUs, resolutions and
scalability settings will differ; profile your own scene with `stat gpu`.

## Known limitations

- **Single player.** There is no network replication: in a multiplayer
  session every machine runs its own weather, and they will not match.
- **No saved weather.** Every session starts at the configured day.
- Polar day and polar night are modelled honestly: day length returns a true
  24 h or 0 h past the polar circle, and every day-state getter (`IsNight`,
  `GetDayPhase`, `SunIntensity`) is derived from solar **elevation**. Check
  `HasSunriseToday()` before reading `GetSunriseHour` / `GetSunsetHour`, which
  carry no meaning on those days.
- Snow is simulated at two altitude bands and interpolated in between — it is
  a per-world model, not a per-pixel terrain field. The contract for your
  materials is **snow where `WorldPosition.Z >= SnowLineZ`** — e.g.
  `saturate((WorldPosition.Z - SnowLineZ) / 10000)`. With no snow in either
  band the channel returns a huge Z, so that expression correctly evaluates to
  zero everywhere.
- The under-roof sensor is a cone of line traces above the camera on the
  **`ECC_Visibility`** channel, so anything that blocks visibility counts as a
  roof: a large glass skylight shelters you from the rain, and so does dense
  foliage. Give those meshes their own channel if you need to tell them apart.

## License

Free, distributed exclusively through Fab; use is governed by the Fab EULA.
See `LICENSE.txt` for copyright and third-party notices.

## Support

**Bugs and questions:** https://github.com/jurizuInteractive/geoweather-docs/issues
**Private enquiries:** jurizu.interactive@gmail.com

Please say that you use Geo Weather Lite, and include the relevant lines from
`Saved/Logs/<Project>.log` — the plugin logs under the `LogGeoWeather`
category — and the output of `Weather.Sensors`, which dumps the whole
atmospheric state in one block.

`Docs/` has three guides: the atmosphere layer, the precipitation VFX and the
demo materials. The physics itself is documented as comments next to the
code it describes.
