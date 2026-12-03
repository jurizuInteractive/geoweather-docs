# Geo Weather — FAQ

Answers to the questions that come up most often, and to the traps that are easy
to fall into. If your question is not here, open an
[issue](https://github.com/jurizuInteractive/geoweather-docs/issues) — the answer
gets added to this page.

---

### The clock runs far faster (or slower) than I set

`DayLengthRealMinutes` in `DefaultGame.ini`, section
`[/Script/GeoWeather.WeatherSubsystem]`. Note it is **real minutes per in-game
day**, not the reverse: `240` means a full day takes four real hours.

Almost everything else scales off that clock — weather event duration, lightning
cadence, wetness and snow integration — so a value far from the 5-minute default
changes the feel of the whole simulation. That is intended.

### A weather event lasts much longer than the seconds I asked for

`Weather.Event 4 180` does not mean 180 real seconds. The number is **seconds on
the reference clock** — a 5-minute day at speed 1 — which is 14.4 *game hours*.
At `DayLengthRealMinutes=240` and `Weather.Speed 1`, those 14.4 game hours are
about 2.4 real hours.

This is deliberate: an event always occupies the same slice of a day, whatever
the length of the day.

### Same `WeatherSeed`, different weather

Check these first:

- `FixedStepGameHours` must be above 0 (0.01 by default). The server then
  simulates in fixed steps of game time whatever the framerate; 0 makes it step
  once per frame with that frame's duration, and the model is sensitive to the
  step, so two runs with the same seed drift apart within about 40 game days.
- The seed has to be set before the first tick: it is read at `Initialize`.
- To be safe, keep the time settings the same: `DayLengthRealMinutes`, and
  `Weather.Speed` set at BeginPlay. (Measured: a speed change applied 8 steps
  later in one of two runs left a simulated century identical except for the
  on-screen gusts, but this is not guaranteed for every setting.)

On-screen gusts run on real time on purpose, so they can differ between two
runs; they never feed the simulation or the diary.

Note that only the **authoritative** side rolls the seeded stream. On a network
client, hail timing is drawn from a separate, non-seeded stream on purpose, so
hail can still be seen locally without shifting the simulation stream.

### It rains but I see no particles / hear no audio

The plugin ships its effects and sounds in `Content/`, and the renderer finds
them on its own. If one is missing, the log says which, in a `[WeatherRenderer]`
line: the plugin degrades quietly and tells you exactly what is missing.

Also check the under-roof sensor: if the camera is under geometry that blocks
`ECC_Visibility`, precipitation VFX and audio are suppressed on purpose. A glass
skylight and a dense tree canopy both count as a roof.

### Daylight blows out to pure white

Enable **Project Settings → Rendering → Default Settings → "Extend default
luminance range in Auto Exposure settings"**, then restart the editor. The plugin
emits real lux values; without the extended range the auto-exposure clips. The
renderer warns about this in the log on startup.

### The oaks in the demo map have no leaves

The demo oaks are Nanite assemblies (trunk and branches plus thousands of
instanced leaf bunches), and UE 5.8 ships Nanite Foliage off. Without it they
render leafless, in the editor and in a packaged game. Add this to your
project's `Config/DefaultEngine.ini` and restart the editor:

```ini
[/Script/Engine.RendererSettings]
r.Nanite.Foliage=1
```

The first load of the demo map then builds the tree assemblies once (about
16 minutes on our test machine) and they stay cached. A packaged build needs
nothing else.

### The console commands do not exist in my packaged build

Correct, and intended: all 46 `Weather.*` commands live under
`#if !UE_BUILD_SHIPPING`. Use a Development build to drive them.

### On a client, precipitation differs for a moment from the server

By design: derived values that are **not** replicated (precipitation intensity
and type among them) are recomputed per client, so they can differ by a moment
between machines. Authoritative gameplay must read them **server-side**
and replicate the result — see `Docs/multiplayer_guide.md`.
