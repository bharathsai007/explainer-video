# 133 · Satellite Logistics Desk (`satellite-logistics-desk`)

## Visual DNA & Aesthetic Direction
Designed for **logistics, shipping, supply-chain and geopolitics documentaries** where the argument lives on a map. The film alternates two worlds: a bright **satellite-textured map plate** and a dark **teal desk** carrying one piece of evidence at a time.
- Land is a procedural satellite texture (noise relief lit from the north-west, green/boreal/desert biomes) clipped to hand-traced coastlines; ocean is deep navy with a shallow-water glow along every coast.
- Places are **orange pins with serif label plates** (dark box, thin white border, white leader line). Plates keep a constant screen size at every zoom.
- Movement of goods is a **red route line** that draws along real waypoints; the alternative or blocked path is the same red, **dashed**.
- Evidence inserts on the desk: a **pictogram grid** (one icon per unit), a **paper document** with greeked body text and two real lines under a yellow highlighter, and a **stat block** (white heading, large blue figure, blue caption).

## Color Palette & Material Tokens
| Role | Hex | Usage |
| :--- | :--- | :--- |
| Desk Teal | `#0E2733` | Evidence-desk backdrop, portrait bands above and below the map |
| Ocean Navy | `#123A63` | Sea fill (darkens to `#0A2444` at the edges) |
| Route Red | `#E23B3B` | Route lines, the one unit that matters in a pictogram grid |
| Pin Orange | `#F28C28` | Pin dots and the pulsing incident marker |
| Stat Blue | `#5BB8F0` | Big figures and their caption line, nothing else |
| Highlighter | `#FFE14A` | Document highlight sweeps only |

## Typography
- **Place names:** Georgia bold, white, inside the label plate (30px landscape, 34px portrait).
- **Headings and figures:** Inter 800. One figure per beat, 104–170px.
- **Documents:** Courier New bold for the title and the two quoted lines; every other line is a grey bar.

## 4-Act Short-Film Choreography (20 Seconds)
1. **Act 0 · One Canal (`0.0s–5.0s`)** — Extreme close-up on the pin, then a fast pull-out to an aerial wide as the red route races in from the east and continues to its destination. Stat block lands at `2.6s`.
2. **Act 1 · The Detour (`5.0s–10.0s`)** — Cut to a medium push-in on the incident (pulsing orange rings, green-grey date tag). At `6.6s` the camera cranes back and south; the dashed detour draws around the continent and its stat lands at `8.9s`.
3. **Act 2 · The Queue (`10.0s–15.0s`)** — Cut to the desk. Locked-off pictogram board with a slow 3.5% push: one red unit labelled above, 400 white units filling row by row while the blue counter climbs.
4. **Act 3 · The Bill (`15.0s–20.0s`)** — A page rises onto the desk; the highlighter sweeps the two quoted lines (`16.2s`, `17.0s`); the page slides aside and the final figure settles on a static frame.

## Camera Rules
- The map camera is **geographic**: keyframes of `[time, lon, lat, pixels-per-degree]`, eased, with zoom interpolated in log space so a pull-out reads as one physical move.
- One strong move per act (pull-out, crane-back). Evidence inserts stay nearly still.
- Clouds sit on a parallax layer 12% faster than the ground. Cuts are a 0.14s dip to near-black, never a flash.

## Dual-Aspect Rules (`16:9` Landscape & `9:16` Shorts)
- **Landscape (`1920x1080`)**: the map is full-bleed. Stat blocks sit on open ocean, anchored to a lon/lat so they travel with the map, and stay above `y = H - 320`.
- **Portrait (`1080x1920`)**: the map becomes a plate from `y = 330` to `y = 1250` between two desk bands. Act title goes in the top band (`y = 250`); the stat block goes in the bottom band, ending above `y = 1560` so it clears the caption.
- Portrait cannot show a whole ocean route at once: **truck the camera with the route head** instead of zooming out.
- Give every pin its own label offset per aspect; pins closer than 40px to the plate edge are hidden.

## Audio & Sound Design Cues
- **BGM**: `"docu_drone"`.
- **SFX**: `sub_drop` + `whoosh` on the opening pull-out; `radar_ping` when a route arrives; `shutter` on each cut; `stamp` on the incident; `data_tick` while the pictogram grid fills; `paper_flip` and `marker` on the document; `chime` on each final figure.

## Production Anti-Patterns
- **Never** use a flat-colour or neon-outline map; the land must carry texture and relief.
- **Never** put more than one figure on screen, or use Stat Blue for anything but figures.
- **Never** fill a document with readable small print; only the highlighted lines are real text.
- **Never** scale pin plates with the map zoom, and never let two plates overlap.
- **Never** call `Math.random()` or `Date.now()`; terrain, clouds and greeked lines come from `noise2D`.
