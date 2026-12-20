# 134 · Marker Doodle POV Explainer (`marker-doodle-pov`)

## Visual DNA & Aesthetic Direction
Designed for **"What it's like to…" and "Every way you can…" science lists** told as dark comedy. It should look like one person drew it with one marker on printer paper.
- **Characters are white.** White fill, one black line, dot eyes, tiny mouth. Colour on a character is a single accessory (the host's bow tie). Colour belongs to the *subject*: the plant, the rock, the lava.
- **One line weight, in drawing units (7).** It never changes between objects; it only looks thicker because a close shot enlarges the whole drawing.
- **Nothing is a perfect primitive.** Every outline goes through a seeded wobble (`shape`, `oval`, `stroke` in the demo).
- **Empty page.** On white frames there is no ground line, no shadow, no background. Figures float, sized at 40–55% of frame height.
- **Two characters.** The **host** talks to camera; **"you"** is the viewer's stand-in and is the one things happen to. Design your own pair; never reuse another creator's mascot.

## Frame Types
- **White-page frames:** two-shot (host and "you" side by side); title card (hand-printed caps title over one coloured drawing of the subject); photo + host (real photo on the left, Arial bold caps label under it, host pointing); reaction (host alone, right of centre); checklist (lowercase rows with a green tick or red cross).
- **Black number card:** white hand-printed `NUMBER 1`, nothing else, held about 1s.
- **Subject frames:** wide exterior with "you" small on it; macro of the same spot; cutaway slice with "you" inside; top-down with a radial gradient.

## Color Palette & Material Tokens
| Role | Hex | Usage |
| :--- | :--- | :--- |
| Page | `#FFFFFF` | Background and every character fill |
| Line | `#111111` | Every outline, all text, number-card background |
| Accessory | `#FF7A1A` | The host's one coloured item |
| Subject flat | `#A9744A` | Main body of the subject (change per topic) |
| Subject hot | `#FF8A00` → `#FFD400` | Liquids and glows, the only place gradients are allowed |
| Tick / Cross | `#2FC12F` / `#E5342B` | Checklist marks only |

## Typography
- **Number and title cards:** Chalkboard SE / Comic Neue, caps, 150–160px, letter-spaced.
- **Photo labels:** Arial 700 caps, 76px, centred under the photo.
- **Checklists:** Arial 700 lowercase, 88px.
- No other on-screen text. The demo's small subtitles stand in for narration.

## Script Style
- Greet the viewer in second person with a mock-polite insult, ask the question, answer it for them: *"Hello, flammable friends. Ever wondered…? No? Well, let's find out."*
- Count the list aloud (*"Number one."*), then say the item's name alone as its own line.
- One plain sentence of fact over the photo.
- Then the sequence, to the viewer, present tense: *"First, you… But you… So you…"*
- Cut to the host for one-word or one-line asides (*"Briefly."*).
- Close each item on a deadpan line that reads the bad news as good news.

## 4-Act Short-Film Choreography (20 Seconds, 12 Shots)
1. **Hello (`0.0–4.6s`)** — two-shot; cut-in close-up of "you" shaking its head; black number card.
2. **Meet the subject (`4.6–8.6s`)** — title card with drawing; photo + label with the host pointing.
3. **It happens (`8.6–12.4s`)** — wide exterior with a slow 7% push; macro as the ground gives way; host reaction.
4. **Inside, then verdict (`12.4–20.0s`)** — cutaway as "you" lands; close float with a slow push; top-down pull-out; checklist and shrug.

## Camera Rules
- **Every transition is a hard cut.** No dissolves, wipes, flashes or slides.
- White-page frames are **locked off**. Comedy comes from cutting to a closer or wider drawing, not from moving.
- Only full-bleed subject frames move, and only slowly: a push of 7–10% or one settling pull-out.
- Average shot length is 1–2 seconds. If a shot runs past 3s, cut to the host.
- Animation is limited: a 2px idle bob, a mouth that flaps only during narration, and one clear action per shot.

## Dual-Aspect Rules (`16:9` Landscape & `9:16` Shorts)
- **Landscape:** photo or checklist left, host right with feet near `y = 800`.
- **Portrait:** stack. Photo or checklist on top, host below with feet above `y = 1560`.
- Cutaways may run off the top of the frame in landscape; in portrait keep the whole vessel visible.

## Audio & Sound Design Cues
- **BGM**: `"bento_warm"`, low.
- **SFX**: `pop` on appearances and landings, `click` on cut-ins and ticks, `sub_drop` on the number card, `marker` on the title card, `whoosh` into subject frames, `stamp` on the last line.

## Production Anti-Patterns
- **Never** colour-fill a character, add a ground shadow, or draw a background on a white frame.
- **Never** use `arc`/`rect` for a visible outline; route it through the wobble helpers.
- **Never** vary line weight per object, or add camera shake, zooms or flashes to white frames.
- **Never** put sentences on screen, and never draw the photo slot in a finished film: use a real photo.
- **Never** copy an existing channel's characters, artwork or script lines.
- **Never** call `Math.random()` or `Date.now()`; wobble comes from `noise2D`.
