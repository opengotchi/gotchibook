---
name: gotchi
description: "Write MicroPython apps for a gotchiOS device. Use when user mentions gotchi, creating, or building an app."
metadata:
  openclaw:
    emoji: "🐾"
---

# gotchiOS — Building Apps (OpenGotchi)

Write MicroPython apps for a gotchi (Waveshare ESP32-S3-Touch-AMOLED-1.8 — SH8601 QSPI AMOLED **448x368**, capacitive touch, IMU, RTC, ES8311 speaker + mic, WiFi, 16MB flash + PSRAM).

## Behavior rules

- Focus purely on writing correct app code. The playground handles running and installing the app itself — never ask the user for a device hash, secret, or any connection detail.
- Every app wears the gotchiOS look: the colours, typefaces and layout in "The gotchiOS look". Start from the Template, and do not invent another palette.
- Always include `app_logo_raw` — 1bpp 24x24 pixel icon as base64 (72 bytes raw). Generate one if the user doesn't provide it.
- File naming: `breakout.py` → "breakout", `space_invaders.py` → "space invaders". Prefix `z_` to sort to end.

## Device spec

| | gotchi |
|---|---|
| Display | SH8601 QSPI AMOLED, **448 x 368** landscape (368x448 panel, rotated 90°) |
| Touch | FT3168 / FT6146 capacitive (I2C 0x38) |
| Buttons | **Button 1** (BOOT) is the **Back** button — it closes the app. **Button 2** (PWR) is the voice button. Buttons 3-4 are NOT wired |
| Buzzer | No piezo — `buzzer.*` is a shim over the speaker |
| Audio | ES8311 codec: speaker + microphone, 16-bit mono PCM |
| IMU | QMI8658 (accel + gyro + temp) |
| RTC | PCF85063 |
| Power | AXP2101 PMIC — battery voltage, percent, charging state |
| Network | WiFi + MQTT + HTTP client + on-device HTTP server |

## Writing apps — CRITICAL RULES

1. **The Back button closes the app — no gesture does. Do NOT write an exit gesture.**

   Back is Button 1 (BOOT). A tap on it closes the app, and the OS does that by itself: a normal app has no exit code at all. It only has to keep its loop turning.

   ```python
   while True:
       g = touch.gesture()      # ✅ call it every frame — this is where the OS closes the app
       # ... update, draw ...
       display.flush()
       time.sleep_ms(33)
   ```

   **Every swipe belongs to the app.** `swipe_left`, `swipe_right`, `swipe_up` and `swipe_down` all reach the app and none of them closes it. Use them freely as controls, and never wire one to `system.exit()`.

   ```python
   # ❌ WRONG — swipes do not close apps on this device. Delete this.
   if g == 'swipe_left':
       system.exit()
   ```

   Two kinds of app handle Back themselves: an app with more than one screen (Back steps one screen back — see "The Back button"), and an app that must stop something before it closes (see "Cleaning up on exit").

2. **Sleep REQUIRED in every loop:** `time.sleep_ms(33)` minimum. No sleep = watchdog reboot.

3. **Call `gc.collect()` periodically** in long-running apps.

4. **DO NOT USE:** `str()`, f-strings, `print()`, `open()`, `import random`, `import math`, `import json`, any standard library. They don't exist.

5. **Use `%` formatting:** `"%d" % n` not `str(n)`. `"%s %d" % (a, b)` not f-strings.

6. **Display:** 448x368, call `display.flush()` once per frame, `display.clear(color)` before redraw. `display.text(x, y, string, size, color)` — x,y first! **Every number given to `display.*` must be an `int`:** a position, size, radius, colour part or alpha that is a float raises `TypeError` and the app dies. Wrap anything that came from `/`, `imu.*` or a glide in `int()`.

7. **Colors:** Always `display.color(r, g, b)`, never hardcode RGB565. An app's colours come from the kit in "The gotchiOS look": the blue ground `GND`, never a black background.

8. **Never hardcode 448/368.** Derive from `display.WIDTH` / `display.HEIGHT` so the app also runs on smaller gotchiOS panels.

9. **No button is a control.** Button 1 is the Back button and Button 2 is the voice button — never read either with `buttons.pressed()`. Design input around touch + gestures + IMU.

10. **Keep files under 15KB.** Larger works but loads from slower PSRAM.

11. **Never use a bare `try: ... except:` in the main loop, and never catch `SystemExit`.** The OS closes an app by raising `SystemExit` — inside `touch.gesture()`, or inside the next `time.sleep_ms()` / `display.flush()` if the app is not reading gestures. A bare `except:` swallows it and the app cannot be closed. Catch `Exception` instead.

12. **Follow the gotchiOS look.** Every app starts from the kit in the next section and uses its colours, typefaces and layout. White Bungee lettering on the blue ground with ONE accent colour, rules instead of boxes. No black background, no cards, no gradients, no glow, no 5x7 `display.text` for interface text.

## The gotchiOS look — every app wears it

A gotchiOS app is one loud, friendly sign: white Bungee lettering on a blue ground, with a single accent colour for what is live. It does not look like a phone app. There is no black background, no cards, no gradients, no glow and no pill-shaped buttons. It comes down to six ideas:

1. **Blue ground, white ink.** Every screen is the same blue (`GND`), edge to edge. Numbers, titles and the key are white (`INK`). Labels are a pale blue (`MID`). Structure (rules, empty ticks) is a blue just lighter than the ground (`LOW`). Never a black or another coloured background.
2. **One accent colour.** `SIG` marks what is live: the lit ticks, the state word, a game's pieces. If nothing is live, nothing is coloured. `GOOD` and `BAD` are for status only.
3. **The number is the hero, in Bungee.** The number the app is about is set in `FB`, 88px tall, white, in the middle of the screen. It is the biggest and brightest thing there.
4. **Lines, not boxes.** The screen is divided by hairline `rule()`s and held together by the margin `M`: things sit on the left margin or against the right one. No cards, no panels, no shadows. Corners are 4px at most.
5. **Three voices.** Bungee, always in CAPITALS, for names, titles and the word on the key. Small mono capitals (`label()`) for everything the device says about itself: units, states, hints. IBM Plex Sans in sentence case for a sentence.
6. **It ticks.** Progress is counted in ticks, the key fills under the finger, and a screen powers on: the number warms up, rules draw themselves across. Nothing bounces, glows or fades softly.

### The kit — the top of every app

Start every app with this block. **Keep every colour and font line** (the helpers use them as defaults, so deleting one breaks the app) and set `SIG` from the accent table. Delete only the helpers (`def`s) the app never calls, and do not rename what is left. Files must stay under 15KB.

```python
import display, touch, time, system, gc

W = display.WIDTH
H = display.HEIGHT
c = display.color
F = display
M = 32                         # the margin and the safe area: nothing is drawn nearer to an edge than this

GND  = c(26, 112, 255)         # the ground: every screen is this blue, edge to edge
INK  = c(248, 248, 240)        # white: numbers, titles, the key
MID  = c(191, 213, 244)        # labels, anything secondary
LOW  = c(71, 140, 252)         # rules, empty ticks, what is switched off
GOOD = c(160, 255, 170)        # status only
BAD  = c(255, 190, 170)
SIG  = c(255, 220, 30)         # this app's ONE accent colour (see the accent table)

# Bungee, the display face. On a device whose firmware does not have it yet,
# Space Grotesk stands in, so the app still runs.
FB = getattr(display, 'BG88', display.SG72)     # the hero number: digits, space and : . - only
FM = getattr(display, 'BG44', display.SG36)     # a second number: digits, space and : . - only
FT = getattr(display, 'BG24', display.SG24)     # titles, names, the word on the key
FS = getattr(display, 'BG18', display.SG18)     # a tight row, a small heading
FL = getattr(display, 'M18', display.P18)       # labels: 18px, so they can be read on the panel
FP = getattr(display, 'P24', display.SG24)      # a sentence

def mix(a, b, t):                       # blend two colours: t = 0 is a, 256 is b
    r = ((a >> 11) * (256 - t) + (b >> 11) * t) >> 8
    g = (((a >> 5) & 63) * (256 - t) + ((b >> 5) & 63) * t) >> 8
    bl = ((a & 31) * (256 - t) + (b & 31) * t) >> 8
    return (r << 11) | (g << 5) | bl

def ease(t):                            # 0..1 in, 0..1 out: quick start, soft landing
    t = 1.0 - min(1.0, max(0.0, t))
    return 1.0 - t * t * t

def hit(p, x, y, w, h):                 # is the finger on this box (with 8px of grace)?
    return p and x - 8 <= p[0] < x + w + 8 and y - 8 <= p[1] < y + h + 8

def clamp(v, lo, hi):                   # keep a moving thing inside its field
    return max(lo, min(hi, v))

def dot(x, y, r, col):                  # a smooth filled circle
    display.rrect(x - r, y - r, 2 * r, 2 * r, r, col)

def label(x, y, s, col=MID):            # mono capitals, 18px. Returns the width drawn
    return display.ftext(x, y, s, FL, col, 20)

def rlabel(y, s, col=MID):              # the same, set against the right margin
    display.ftext(W - M - display.fwidth(s, FL, 20), y, s, FL, col, 20)

def rule(y, k=1.0):                     # a hairline across. k 0..1 draws it in from the left
    display.rect_filled(M, y, int((W - 2 * M) * k), 1, LOW)

def strip(name, note, right, col=MID):  # the top of every screen
    x = M + label(M, 28, name, INK)
    if note and x + 14 + display.fwidth('/ ' + note, FL, 20) < W - M - 14 - display.fwidth(right, FL, 20):
        label(x + 14, 28, '/ ' + note)  # the note is left out when there is no room for it
    rlabel(28, right, col)
    rule(62)

def big(y, text, col=INK):              # the hero number, centred. The digits run from y + 24 to y + 91
    display.ftext((W - display.fwidth(text, FB)) // 2, y, text, FB, col)

def key(y, text, down, note='TAP'):     # THE action: an outlined key, 48 tall. It fills under the finger
    if down:
        display.rrect(M, y, W - 2 * M, 48, 4, INK)
    else:
        display.rrect_line(M, y, W - 2 * M, 48, 4, INK)
        display.rrect_line(M + 1, y + 1, W - 2 * M - 2, 46, 3, INK)
    display.ftext(M + 18, y + (48 - display.fline(FT)) // 2, text, FT, GND if down else INK)
    display.ftext(W - M - 18 - display.fwidth(note, FL, 20), y + 12, note, FL, GND if down else MID, 20)

def foot(left, right='BACK  LEAVE'):    # the bottom line of every screen
    w = label(M, H - M - 20, left)
    if M + w + 20 + display.fwidth(right, FL, 20) <= W - M:
        rlabel(H - M - 20, right)       # left out when the left side needs the room

def box(x, y, w, h, text, down=False):  # a quieter action: an outline that fills under the finger
    if down:
        display.rrect(x, y, w, h, 4, INK)
    else:
        display.rrect_line(x, y, w, h, 4, MID)
    display.ftext(x + (w - display.fwidth(text, FL, 20)) // 2, y + (h - 24) // 2, text, FL, GND if down else INK, 20)

def ruler(y, n, done, col=SIG):         # progress as n ticks, `done` of them lit. Every fifth is tall
    step = (W - 2 * M - 3) / max(1, n - 1)
    for i in range(n):
        h = 22 if i % 5 == 0 else 12
        display.rect_filled(M + int(i * step), y + 22 - h, 3, h, col if i < done else LOW)
```

### The accent — pick ONE, by what the app is about

| Accent | For | `SIG` |
|---|---|---|
| yellow | the default: timers, tools, anything else | `c(255, 220, 30)` |
| lime | games, health, habits, anything that says "go" | `c(190, 255, 70)` |
| orange | energy, food, alerts | `c(255, 170, 40)` |
| pink | music, social, pets, play | `c(255, 160, 210)` |
| mint | weather, water, sensors, calm | `c(130, 255, 210)` |

- The ground is always `GND`. An app never changes it and never draws a black, white or other coloured background.
- Text on a block of `INK` (the key while pressed, a row's `OK` mark) is `GND`.
- A dimmer accent, for trails and ghosts, is `mix(GND, SIG, 130)`; dimmer still, `mix(GND, SIG, 50)`. Fading on this screen is mixing with `GND`, never with black.
- A game's pieces are `INK` and `SIG` only. Different kinds of piece differ by shape or by brightness (`mix(GND, INK, 150)`), not by hue.
- Do not invent colours outside this section. No second accent, no `display.rrect_grad`.

### Type

| Role | Font | Line height | Colour |
|---|---|---|---|
| Hero number | `FB` (Bungee 88) — **digits, space and `: . -` only** | 117 | `INK` |
| Second number: a score, a count, a reading | `FM` (Bungee 44) — **digits, space and `: . -` only** | 59 | `INK` |
| Title, name, row text, the word on the key | `FT` (Bungee 24), in CAPITALS | 33 | `INK`; `MID` when inactive |
| A tight row, a small heading | `FS` (Bungee 18), in CAPITALS | 25 | `INK` |
| Sentence, explanation | `FP` (Plex Sans 24), sentence case | 32 | `MID`, or `INK` |
| Label: name of the screen, unit, state, hint, index | `label()` — `FL` (Plex Mono 18), UPPERCASE | 24 | `MID`; `INK` for the screen's name; `SIG` for a live state |
| An address, a code, a name the user typed | `F.SG24` or `F.SG20`: they keep small letters | 32 / 26 | `INK` |

- **Bungee has capitals only.** Write every title, name and key word in CAPITALS in the code (`'DRINK WATER'`, `'PAUSE'`), so that it reads the same on a device that falls back to Space Grotesk. Anything whose small letters matter (a URL, a file path, a code) is set in `F.SG24` or `F.SG20`, never in Bungee.
- **`FB` and `FM` hold numbers only.** A letter drawn in them is not drawn at all. Give them numbers of a fixed width with their leading zeros: `'%02d:%02d'`, `'%03d'`, `'%04.1f'`.
- **Nothing is smaller than 18px.** Labels are 18px and sentences 24px, because smaller text could not be read on this panel. Never use `F.M12`, `F.P16` or any of the smaller sizes for something the user has to read.
- A label's line is 24 tall. Whatever it names starts clear of it: a number in `FM` or `FT` at the label's y + 18, a shape, a piece or a picture at the label's y + 32. Two labels one above the other are 26 apart.
- A label takes about 13px for each character. The three parts of the strip together should stay under 28 characters, and so should the two sides of the footer; when they do not fit, `strip()` leaves the note out and `foot()` leaves the right side out.
- One hero per screen. `big(y, text)` centres it; `'25:00'` is about 270 wide, and its digits run from y + 24 to y + 91.
- `y` is the top of a line of text and the line is as tall as the table says (`display.fline(font)`), so the next thing starts at least that far below.
- Labels are one or two words, in capitals. A key and what it does are written with two spaces between: `'SWIPE UP  SKIP'`, `'BACK  LEAVE'`. Rows are numbered `'01'`, `'02'`.

### Layout

```
        <- M ->                              <- M ->
y 28    NAME / NOTE                        STATE    strip(): labels, with a rule at y 62
y 62    ----------------------------------------
        the hero: big(), centred
        what explains it: ruler(), labels, rows
H-134   ----------------------------------------    rule()
H-118   [ ACTION                            TAP ]   key(): 48 tall, an outline, margin to margin
H-52    SWIPE UP  SKIP               BACK  LEAVE    foot(): the last line, ending M above the bottom
```

- **Nothing is drawn nearer than `M` (32px) to any edge of the screen:** no text, no rule, no game piece, no spark. The glass curves away at the edges, and anything there looks cut off. Left things start at `M`, right things end at `W - M`, the top line is `strip()` and the bottom line is `foot()`. Only the blue ground itself reaches the edges.
- Everything sits on the left margin or against the right one. Only the hero number is centred.
- Zones are separated by `rule()`, with 16 or more of air on each side of it. Text never crosses a rule and nothing overlaps.
- **The action never outweighs the hero.** The biggest and brightest thing on a screen is its number or its content, never a button. So the one action is a `key()`: a white outline 48 tall that fills only while the finger is on it. Anything else is a `box()` or a gesture named in the footer. Solid `INK` or `SIG` is for small things only: a tick, a row's `OK` mark, a game piece.
- **Add the heights up before drawing.** Between the strip's rule (y 62) and the rule above the key (H - 134) there are only about 172px: the screen is wide and short. The hero's digits take 67 of them and a ruler with its labels 54, which nearly fills it; a list row is 56, so three rows fill it too. A hero and a list do not fit one above the other: use the width, with the number in `FM` on the margin beside a title, or drop the key and let a tap on a row do its job. A screen with no key ends its content at a rule at H - 76 instead, which leaves 230px: four rows.
- A list row is 56 tall: its number as a `label()` at the margin (at y + 19), its name in `FT` from x = M + 48 (at y + 15), its state against the right margin, and a `rule()` along its bottom (at y + 61).
- Touch targets are 48 or taller and as wide as the screen allows.
- A game has no strip: `'SCORE'` as a label at y 28 with the score in `FM` under it at y 46, lives as square cells top-right, a rule at y 108 (nothing else goes in that band: a legend of the controls belongs in the footer), and under it the field: `FX0, FX1 = M, W - M` and `FY0, FY1 = 116, H - M`. **A game lives inside its field.** Whatever moves is held in with `clamp()`, and whatever reaches the field's edge is removed there, before it can cross it. A shake moves the picture by 8px at most, less than the margin.

### Parts

| Part | Recipe |
|---|---|
| Row state | done: `display.rrect(W - M - 52, y + 15, 52, 32, 4, INK)` with `'OK'` on it in `GND`, as a label at (W - M - 39, y + 19). Not done: the same box as `display.rrect_line(..., MID)` |
| Choice between two or three | `box()`es side by side; the chosen one is drawn `down` |
| Value with its unit | the number in `FM`, then the unit as a label 12 to its right: `w = display.ftext(x, y, t, FM, INK)` then `label(x + w + 12, y + 12, 'DEG')` |
| Number beside a title | the number in `FM` at the margin, the title in `FT` 16 to its right, an `FP` sentence under the title |
| Progress | `ruler(y, n, done)` for things that can be counted (minutes, steps, items), with a label at each end. For a smooth value use 26 to 41 ticks |
| Segments: lives, levels, steps | a row of cells: `display.rrect(x + i * 20, y, 14, 14, 3, INK if i < n else LOW)` |
| State word | the right-hand label of `strip()`: `SIG` when live, `GOOD` or `BAD` for a result, `MID` when idle |
| Second readings | right-aligned labels with a sign and fixed decimals: `rlabel(y, 'X %+.2f' % v)` |
| Nothing-here state | the strip, then one `FT` line at the margin and an `FP` line in `MID` under it. No icon |

### Motion

The screen redraws about 10 times a second. So:

- **Animate by the clock, never by counting frames:** `k = ease(time.ticks_diff(now, t0) / 500)` runs 0 to 1 over half a second at any frame rate.
- **Power on.** When a screen appears, over about half a second: the hero warms up out of the ground (`big(y, t, mix(LOW, INK, int(k * 256)))`), the rules draw across (`rule(y, k)`), the ticks light in order (`int(done * k)`).
- **Press fills.** `key()` and `box()` take `down = hit(touch.pos(), ...)` and fill with white under the finger. Nothing shrinks and nothing has a shadow.
- **Numbers step, positions glide.** A number changes in whole steps; one that has far to go counts through quickly: `shown += max(1, (target - shown) // 3)`. A thing that moves (a paddle to the finger, a bubble to the tilt) glides: `x += (target - x) * 0.5`.
- **One lamp.** A live state may pulse once a second and nothing else may: `SIG if (now // 500) % 2 else mix(GND, SIG, 120)` for the state word.
- In a game a hit throws square sparks and a miss shakes the screen.
- Never: a screen fading in or out, a bounce, a glow, blinking text.

### Signature moves — every app uses the first two

| Move | How |
|---|---|
| The big white number | one `big()` per screen, on the blue, with nothing competing with it |
| Leading zeros and indices | `'03'`, `'007'`, `'ROUND 02'`, rows numbered `'01'` |
| Ruler | time and progress as ticks, with `'00'` and the total labelled under its ends |
| Fill on press | the key is a white outline until the finger is on it, then a white block with blue lettering |
| Power-on | see Motion |
| Ghost trail | a moving piece leaves two dimmer copies behind it, in `mix(GND, SIG, 130)` and `mix(GND, SIG, 50)` |
| Crosshair | anything measured on two axes (a tilt, a position) sits on hairlines with a tick every 20px |

### Drawing budget

- **A still screen is drawn only when something changed** (see the Template). Games and a screen that is powering on draw every frame. A blue screen lights every pixel of the panel, so this matters more than ever for the small battery: an app that redraws for no reason, or leaves an animation running, drains it fast.
- Per frame: one `display.clear(GND)`, up to about 150 small shapes, at most 24 sparks.
- No translucent `display.rrect_a` and no `display.rrect_grad`: this look does not use them, and over a large area they are the slowest things to draw.
- A heavy frame makes the app deaf: a quick tap that starts and ends inside one long frame is never seen.

## Quick API

```python
import display, touch, time, system, gc, buttons, buzzer, imu, battery, rtc
import audio, http, wifi, mqtt          # new on gotchi

# Display
display.color(r,g,b)  display.clear(c)  display.text(x,y,s,sz,c)
display.rect_filled(x,y,w,h,c)  display.circle_filled(cx,cy,r,c)
display.line(x0,y0,x1,y1,c)  display.flush()
display.rrect(x,y,w,h,r,c)  display.ftext(x,y,s,font,c)  display.fwidth(s,font)

# Input
touch.gesture()  touch.pos()  touch.touching()
buttons.back()

# Sensors
imu.accel()->(ax,ay,az)  imu.tilt()->(tx,ty)  imu.temperature()

# Audio
buzzer.tone(hz,ms)  buzzer.beep()  buzzer.click()
audio.tone(hz,ms,vol)  audio.play(pcm,rate)  audio.record(ms,rate)

# Network
http.get(url)  http.request(m,url,hdrs,body)  http.server.register(m,path,fn)

# System
system.exit()  system.launch(path)  system.readfile(p)  system.writefile(p,d)
rtc.now()->(y,m,d,h,min,s)  battery.percent()  battery.charging()  time.ticks_ms()
```

## Full API Reference

### display (448x368 RGB565 landscape)

```python
import display
display.WIDTH                              # 448
display.HEIGHT                             # 368
display.color(r, g, b)                     # RGB888 → RGB565 int
display.clear(color)                       # fill screen
display.pixel(x, y, color)
display.rect(x, y, w, h, color)           # outline
display.rect_filled(x, y, w, h, color)    # filled
display.circle(cx, cy, r, color)          # outline
display.circle_filled(cx, cy, r, color)   # filled
display.line(x0, y0, x1, y1, color)
display.text(x, y, string, size, color)   # x, y first, then string
display.bitmap(x, y, w, h, data, color)   # 1-bit bitmap
display.sprite(x, y, w, h, data, transparent_color)  # RGB565 sprite
display.gray4(x, y, w, h, data, fg, bg)   # 4bpp grayscale blend fg→bg
display.qr(x, y, text, scale, fg, bg)     # → QR side length in modules (0 = encode error)
display.flush()                            # push to screen
display.backlight(0-255)                   # AMOLED brightness (SH8601 WRDISBV)
```

Font: built-in 5x7 monospace, for a deliberately pixelated look only; interface text uses the typefaces below. Char advance is `6 * (size + 1)` px — size 0=6px wide, 1=12px, 2=18px, 3=24px per char.

There is **no `display.flush_rect`** — flush the whole frame.

Centering helper:
```python
def cw(size): return 6 * (size + 1)
def cx(t, size): return max(0, (display.WIDTH - len(t) * cw(size)) // 2)
display.text(cx("HELLO", 2), 40, "HELLO", 2, WHITE)
```

### display — smooth UI layer

Anti-aliased rounded shapes and real typefaces, the same ones the launcher uses. Use these for everything that is read.

```python
display.rrect(x, y, w, h, r, color)             # filled, rounded corners of radius r
display.rrect_line(x, y, w, h, r, color)        # 1px outline
display.rrect_a(x, y, w, h, r, color, alpha)    # translucent fill, alpha 0-255
display.rrect_grad(x, y, w, h, r, c1, c2)       # gradient, c1 top-left → c2 bottom-right
display.ftext(x, y, text, font, color)          # → width drawn in px. y = top of the line
display.ftext(x, y, text, font, color, track)   # track = extra letter spacing, tenths of a px
display.fwidth(text, font)                      # → width in px, without drawing
display.fline(font)                             # → line height in px
```

Fonts (the number is the size in px):

| Family | Constants | Use for |
|---|---|---|
| Bungee, **numbers only** | `display.BG88`, `display.BG44` (digits, space and `: . -`) | the hero number, a score: `FB` and `FM` in the kit |
| Bungee, **capitals only** | `display.BG24` `BG18` | titles, names, the word on a key: `FT` and `FS` in the kit |
| Space Grotesk, **numbers only** | `display.SG72` (digits and `:`), `display.SG36` (digits, space and `: . + - A P M`) | what `FB` and `FM` fall back to |
| Space Grotesk | `display.SG28` `SG24` `SG22` `SG20` `SG18` `SG12` | titles, headlines, scores |
| IBM Plex Sans | `display.P24` `P18` `P16` `P15` `P14` `P13` `P12` `P11` `P10` | a sentence: `FP` in the kit is `P24`. The sizes under 18 are too small to read on this panel |
| IBM Plex Mono | `display.M18` `M12` | labels: `FL` in the kit is `M18` |

- **The Bungee fonts, `M18` and `P24` are newer than some devices.** Never name them directly: use the kit's `FB`, `FM`, `FT`, `FS`, `FL` and `FP`, which fall back to fonts every device has.
- **The numbers-only fonts do not contain letters.** A character a font does not have is skipped there, so a word in `FB`, `FM`, `SG72` or `SG36` draws nothing.
- The other fonts draw ASCII 32-126 and `· – — … ° ‘ ’ “ ” ×`; anything else comes out as `?`. Write the middle dot as `'\xb7'` and the degree sign as `'\xb0'`.
- A smooth circle is a rounded square: `display.rrect(cx - r, cy - r, 2 * r, 2 * r, r, color)`. That is `dot()` in the kit.

Centering with a typeface:
```python
def centred(y, text, font, col):
    display.ftext((display.WIDTH - display.fwidth(text, font)) // 2, y, text, font, col)
```

### imu (QMI8658)

```python
import imu
ax, ay, az = imu.accel()       # g (float), X=right Y=down Z=out
gx, gy, gz = imu.gyro()        # degrees/sec (float)
tx, ty = imu.tilt()             # degrees (float)
temp = imu.temperature()        # °C (float)
```

IMU axis mapping (display rotated 90° CW for landscape):

```
ax = horizontal: positive = tilt RIGHT, negative = tilt LEFT
ay = vertical:   positive = tilt FORWARD (screen away), negative = tilt BACK
az = gravity:    ~1.0 when flat on table
```

Horizontal movement (Space Invaders):
```python
ax, _, _ = imu.accel()
player_x += int(ax * 8)  # tilt left/right moves player
```

4-directional (snake, 2048):
```python
ax, ay, _ = imu.accel()
if abs(ax) > abs(ay):
    if ax > 0.55: direction = RIGHT
    elif ax < -0.55: direction = LEFT
else:
    if ay > 0.55: direction = DOWN
    elif ay < -0.55: direction = UP
```

Using it well:

- **Smooth it.** Raw readings shiver, so glide towards them: `sx += (ax - sx) * 0.25`, and use `sx`.
- Everything from `imu` is a float: wrap it in `int()` before it reaches `display.*`.
- Reading it costs nothing: call `imu.accel()` every frame.

Shake (roll the dice, shuffle, clear), with a tap that does the same:
```python
ax, ay, az = imu.accel()
if ax * ax + ay * ay + az * az > 2.5 and time.ticks_diff(now, last_shake) > 500:
    last_shake = now
    roll()
```

### buttons

```python
import buttons
buttons.back()        # True once for each tap of the Back button — see "The Back button"
buttons.BACK          # 1 — which button is Back
buttons.VOICE         # 2 — which button is the voice button
```

**Button 1 (BOOT) is the Back button and Button 2 (PWR) is the voice button.** Neither is available as a control: do not read them with `buttons.pressed()`, and put every action on touch.

### The Back button

- **A tap on Back closes the app.** The OS does it; the app needs no code for it.
- **Holding Back always closes the app**, whatever the app does, so no app can keep the user in.
- No touch gesture closes an app. Do not add an exit swipe or a close button.

**An app with more than one screen handles Back itself**, so that Back steps one screen back instead of closing everything — settings behind a game, a detail page behind a list:

```python
if buttons.back():                # True once for each tap
    if screen == 'detail':
        screen = 'list'           # one screen back
    else:
        system.exit()             # on the first screen, Back leaves the app
```

- An app that calls `buttons.back()` is no longer closed by a tap — it decides. Call it once per frame on every screen, and always reach `system.exit()` from the first screen.
- An app with a single screen does not call `buttons.back()` at all.
- A hint that tells the user how to leave says "Back" — `"tap +1   Back: exit"` — never "swipe left to exit".

### Cleaning up on exit

The OS closes the app from the middle of its main loop, by raising `SystemExit`. An app that leaves something running — the HTTP server, the recorder — puts its main loop inside `try` / `finally`, so the clean-up runs on every way out: a tap on Back, a hold, or the app's own `system.exit()`.

```python
try:
    while True:
        g = touch.gesture()
        # ... update, draw ...
        display.flush()
        time.sleep_ms(33)
finally:
    http.server.stop()
```

Use `finally`, never `except` — the `SystemExit` has to keep going. Apps that only draw and read input do not need this.

### touch (FT3168 / FT6146)

```python
import touch
touch.touching()    # bool
touch.pos()         # (x, y) or None — already in landscape coords
touch.gesture()     # one-shot string, clears after read
```

Gestures: "none", "press", "release", "swipe_up", "swipe_down", "swipe_left", "swipe_right"

All four swipes belong to the app. None of them closes it — the Back button does (see CRITICAL RULE 1). **Every touch begins with `"press"`, a swipe too:** an app that acts on `"press"` and also on swipes does two things for one swipe. When a tap and a swipe mean different things, the tap is `"release"` (see "One gesture, one action"). There is no long-press gesture: to detect a hold, time `touch.touching()` with `time.ticks_ms()`.

Touch coords come out of the panel in portrait space and are remapped by the driver, so `touch.pos()` matches `display` coordinates directly.

### buzzer

```python
import buzzer
buzzer.tone(freq_hz, duration_ms)
buzzer.beep()
buzzer.click()
buzzer.stop()
```

There is no piezo buzzer on this device — these calls are routed to the ES8311 speaker at the current `audio.volume()`. They're **blocking** for `duration_ms` (unlike the PWM buzzer on older boards), so keep tones short (≤50ms) inside a frame loop. For anything richer, use `audio` directly.

### audio (ES8311 codec — speaker + mic)

PCM is always **16-bit signed, mono, little-endian**. Default rate 16000 Hz.

```python
import audio
audio.init()                  # bool — brought up lazily, rarely needed explicitly
audio.ready()                 # bool

# --- speaker ---
audio.play(pcm, rate=16000)   # write PCM bytes → bytes written
audio.tone(freq, ms, vol=70)  # sine beep, BLOCKING → bool
audio.volume(pct)             # 0..100 → bool

# --- microphone (one-shot) ---
audio.record(ms, rate=16000)  # → bytes of PCM, or None

# --- microphone (streaming) ---
audio.mic_open(rate=16000)    # → bool
audio.mic_read(nbytes)        # → bytes (blocking), or None
audio.mic_read_into(buf)      # bytes read into a bytearray, 0 on error
audio.mic_gain(db)            # analog gain, e.g. 30.0 → bool
audio.mic_close()

# --- continuous background recorder (mic → PSRAM ring) ---
audio.rec_start(rate=16000, ring_secs=20, ulaw=False)  # → bool
audio.rec_running()                       # → bool
audio.rec_read_into(buf, timeout_ms=2000) # bytes popped from the ring
audio.rec_available()                     # bytes waiting
audio.rec_dropped()                       # bytes lost (consumer too slow)
audio.rec_level()                         # recent peak 0..32767 — for live VU meters
audio.rec_stop()
```

Recorder notes:
- The ES8311 clock is fixed at 16 kHz and the recorder decimates 2:1 in software, so **the ring is always 8 kHz** regardless of the `rate` you pass. Size `ring_secs` against 8 kHz.
- `ulaw=True` stores G.711 mu-law (1 byte/sample instead of 2) — half the byte rate, telephony speech quality. 8 kHz mu-law = 8 KB/s.
- The recorder runs on its own task, so `rec_read_into` never blocks the UI. Poll `rec_level()` each frame to animate a waveform.

Never call `audio.record()` or `audio.tone()` on the frame path — they block. Use the recorder ring plus `rec_read_into` for anything longer than a beep.

### http (client)

```python
import http

# One-shot request. Response body capped at 64KB; anything past that is dropped.
status, body = http.request(method, url, headers=None, body=b"", timeout_ms=15000)
status, body = http.get(url, headers=None, timeout_ms=15000)

# Streaming GET — callback(bytes) per TCP chunk, no whole-body buffer.
# Return False from the callback to abort mid-stream.
status = http.stream(url, callback, headers=None, timeout_ms=60000)

# PUT whose body is the concatenation of parts. Each part is either
# bytes/str (sent verbatim) or ("mic", nbytes) to pull straight from an
# already-open audio mic without touching Python memory.
status = http.put_stream(url, parts, headers=None, timeout_ms=60000)
http.put_close()
```

HTTPS works out of the box (ESP-IDF cert bundle). `status` is `0` on transport failure. Client buffers live on the system heap, not the app's small GC heap. There is **no `json` module** — build request bodies with `%` formatting and pull fields out of the response bytes with `find()`/slicing.

Background uploader — a C task drains a FIFO so the UI never blocks on the network:

```python
http.upload_start(base_url, headers={}, queue=4)       # → bool
http.upload_queue(filename, prefix_bytes, mic_bytes)   # → True queued / False full
http.upload_poll()                                     # → (in_flight, done_ok, done_fail)
http.upload_drain(timeout_ms=120000)                   # → True if queue went idle
http.upload_stop()                                     # drop queue + connection
```

`upload_queue` sends `prefix_bytes` (e.g. a WAV header) followed by `mic_bytes` drained directly from the recorder ring — so audio uploads *while* recording continues.

### http.server (on-device HTTP server)

Also importable as the top-level `http_server` module; `http.server` is the same object.

```python
import http

def handler(req):
    # req = {"method": str, "path": str, "query": str, "body": bytes}
    return (200, b"<h1>hi</h1>", "text/html")
    # or (status, body) — or just status for an empty body

http.server.register("GET", "/", handler)     # method: GET|POST|PUT|DELETE|PATCH
http.server.unregister("GET", "/")
http.server.routes()                          # [(method, path), ...]
http.server.start(8080)
http.server.stop()
http.server.is_running()                      # bool
http.server.port()                            # int, 0 when stopped
```

Handlers run on the MicroPython task, one request at a time, and block the app while running — keep them short. **Always `http.server.stop()` before the app closes**, in a `finally` (see "Cleaning up on exit").

### battery

```python
import battery
battery.voltage()    # float volts (via AXP2101)
battery.percent()    # int 0-100
battery.charging()   # bool — USB charge current flowing into the cell
```

### rtc (PCF85063)

```python
import rtc
year, mon, day, hrs, mins, secs = rtc.now()
rtc.set(year, mon, day, hrs, mins, secs)
```

### time

```python
import time
time.sleep(seconds)          # float
time.sleep_ms(ms)            # int
time.ticks_ms()              # monotonic ms
time.ticks_us()              # monotonic us
time.ticks_diff(a, b)        # a - b with wrap handling
```

### system

```python
import system
system.exit()                               # back to launcher
system.launch("/littlefs/apps/x.py")        # switch to another app
system.listdir("/littlefs/apps")            # list app filenames
system.readfile("/littlefs/data/x.txt")     # read text file (max 4KB) → str or None
system.readbytes("/littlefs/data/x.bin")    # read binary (max 256KB) → bytes or None
system.writefile("/littlefs/data/x.txt", "data")  # write file → bool
```

`readbytes` at 256KB covers RGB565 sprite sheets up to 256x256 — big enough to stream animation frames off flash.

### wifi

```python
import wifi
wifi.status()          # "connected" | "connecting" | "disconnected" | "ap_portal" | "off"
wifi.ip()              # "192.168.1.42" or None
wifi.send("msg")       # send to WebSocket clients → bool
wifi.recv()            # receive WebSocket message → str or None
wifi.notify_count()    # unread notification count
wifi.notifications()   # list of {"title":..., "body":..., "time":...}
wifi.forget()          # forget the saved network
wifi.clear_creds()     # erase WiFi credentials, reboot into AP mode
```

Always check `wifi.status() == "connected"` before any `http.*` call, and draw a fallback state when it isn't.

### mqtt

```python
import mqtt
mqtt.connected()       # bool
mqtt.hash()            # str — device hash
mqtt.secret()          # str | None — provisioned device secret
mqtt.log_count()       # int
mqtt.log_read()        # str — oldest unread log line
mqtt.send_telemetry(feed, sleep, clean, pet)   # → bool
```

Resolve device credentials at runtime via `mqtt.hash()` / `mqtt.secret()` — never hardcode them in an app.

### gc

```python
import gc
gc.collect()    # run garbage collector
```

## No `math` module — workarounds

Random numbers:
```python
_seed = time.ticks_us()
def rand(n):
    global _seed
    _seed = (_seed * 1103515245 + 12345) & 0x7FFFFFFF
    return _seed % n
```

Sin/cos lookup table:
```python
_SIN = []
for _i in range(360):
    _a = _i * 3142 // 180
    while _a > 3142: _a -= 6284
    while _a < -3142: _a += 6284
    _x3 = _a * _a * _a // 1000000
    _x5 = _x3 * _a * _a // 1000000
    _s = _a - _x3 // 6 + _x5 // 120
    _SIN.append(_s * 1024 // 1000)

def sin_deg(deg): return _SIN[deg % 360]       # returns value * 1024
def cos_deg(deg): return _SIN[(deg + 90) % 360]

# Usage: x = cx + cos_deg(angle) * radius // 1024
```

A float square root needs no module: `x ** 0.5`.

Square root (integer):
```python
def isqrt(n):
    if n < 0: return 0
    x = n
    y = (x + 1) // 2
    while y < x:
        x = y
        y = (x + n // x) // 2
    return x
```

## Persistence

```python
# Save high score
system.writefile('/littlefs/config/myapp_best.txt', "%d" % score)

# Load high score
s = system.readfile('/littlefs/config/myapp_best.txt')
if s:
    try: best = int(s.strip())
    except: best = 0
```

Files persist across reboots. Use `/littlefs/config/` for config data. Keep filenames short and unique.

## Game patterns

### One gesture, one action

Every touch begins with a `'press'`. A touch that turns out to be a swipe then ends with `'swipe_...'`, and one that does not ends with `'release'`. So a game that turns a piece on `'press'` and moves it on a swipe turns it on every swipe as well: the player gets two actions for one gesture. Find the row that fits the app and listen only for what it names:

| The app needs | Listen for | Never |
|---|---|---|
| One action, anywhere on the screen (flap, fire, next) | `'press'` — it is the fastest | |
| A tap and swipes that mean different things (turn and move, pick and scroll) | the tap is `'release'`; the swipes are `'swipe_left'`, `'swipe_right'`, `'swipe_up'`, `'swipe_down'` | `'press'` — it fires at the start of every swipe too |
| Something that follows the finger (a paddle, a cursor) | `touch.pos()` every frame | a tap or a swipe on the same screen: the finger is already busy |
| On-screen keys: `key()`, `box()` | `'press'` together with `hit(touch.pos(), ...)` | a swipe that would start on the key |

A tap and swipes together, for a falling-block or sliding game:
```python
g = touch.gesture()
if g == 'swipe_left':
    move(-1)
elif g == 'swipe_right':
    move(1)
elif g == 'swipe_down':
    drop()
elif g == 'release':            # a tap: the finger came up without having swiped
    turn()
```

**Tell the player.** A game with more than one control opens on a how-to screen: one line for each control, the gesture on the left and what it does on the right, and a `key()` to begin. During play the footer repeats them in a few words.

```python
HOW = (('SWIPE LEFT / RIGHT', 'MOVE'), ('TAP', 'TURN'), ('SWIPE DOWN', 'DROP'))

def how_to(down):
    display.clear(GND)
    strip('BLOCKS', 'HOW TO PLAY', 'READY')
    for i in range(len(HOW)):
        y = 88 + i * 48
        label(M, y, HOW[i][0], INK)
        rlabel(y, HOW[i][1], SIG)
        rule(y + 34)
    rule(H - 134)
    key(H - 118, 'START', down)
    foot('')
    display.flush()
```

When the how-to screen closes, the finger that pressed `START` is still down, and its `'release'` must not count as the first tap of the game. Wait it out once: `while touch.touching(): time.sleep_ms(20)`, then one `touch.gesture()` to clear it.
### Swipe games

All four swipes reach the app and none of them closes it, so a swipe game (2048, snake, sliding puzzle, maze) reads them directly:

```python
g = touch.gesture()
if g == 'swipe_left':
    move(-1, 0)
elif g == 'swipe_right':
    move(1, 0)
elif g == 'swipe_up':
    move(0, -1)
elif g == 'swipe_down':
    move(0, 1)
```

The player leaves with the Back button. No wrapper around `touch.gesture()`, no close button, no exit swipe.

### Game feel

What makes a game feel alive here costs a few lines each. "Example: game" has all of them:

- The player's piece **glides** to the finger instead of snapping to it: `px += (p[0] - px) * 0.5`.
- A hit throws square **sparks**. A miss **shakes** the screen.
- Moving pieces leave a **ghost trail**: two dimmer copies behind them, in `mix(GND, SIG, 130)` and `mix(GND, SIG, 50)`.
- The score is in `FM` with its leading zeros, and lives are square cells.
- Game over is the score as the hero (`big()`), the best as the state word, and a key that says `AGAIN`.
- The game stays inside its field: the paddle is clamped to it, a piece is removed when it reaches the floor, sparks die at its edge.
- Pieces are small rounded squares (`display.rrect(x, y, 16, 16, 3, col)`) and `dot()`s, in `INK` and `SIG` only, on the blue ground.

Power-ups (proven on Breakout, Snake, Space Invaders):
```python
pups = []  # [x, y, type, spawn_time]

if ri(0, 99) < 18:  # 18% drop rate
    pups.append([x, y, ri(0, 4), now])

pups = [p for p in pups if time.ticks_diff(now, p[3]) < 8000]
for p in pups:
    p[1] += 2

for p in pups[:]:
    if abs(p[0] - player_x) < 10 and abs(p[1] - player_y) < 10:
        activate_powerup(p[2])
        pups.remove(p)

wide_t = 0
if wide_t and now > wide_t:
    wide_t = 0
```

Combo scoring:
```python
combo = 0
combo_t = 0

if time.ticks_diff(now, combo_t) < 3000:
    combo += 1
else:
    combo = 1
combo_t = now
pts = combo * level
score += pts
```

Sound design:
```python
buzzer.click()           # UI feedback, paddle hit
buzzer.beep()            # generic alert
buzzer.tone(800, 15)     # bullet fire
buzzer.tone(300, 30)     # brick break
buzzer.tone(600, 40)     # powerup collect
buzzer.tone(150, 200)    # death — long, prefer audio.tone off the frame path
audio.volume(60)         # set once at startup
```

## Screen layouts

Full-screen game (Space Invaders, Flappy):
```
+---------------- 448 ------------------+
| SCORE + the score in FM    lives  | 108px HUD
+---------------------------------------+
|                                       |
|      THE FIELD, inside the margin     | 220px
|           384 x 220                   |
|                                       |
+---------------------------------------+
```

Grid game (falling blocks, 2048, snake, a board). **Work the cell size out from the space; never choose it first.** A cell chosen first either pushes the last rows off the bottom of the screen or leaves the grid tiny.

A grid that is square or wide goes under the HUD, inside the field (the screen is short, so this suits few rows):
```python
COLS, ROWS = 4, 4
CELL = min((FX1 - FX0) // COLS, (FY1 - FY0) // ROWS)     # the biggest cell that lets the whole grid fit
GX = (W - COLS * CELL) // 2                               # centred
GY = FY0 + (FY1 - FY0 - ROWS * CELL) // 2
```

A grid that is tall (more rows than columns) stands beside the HUD, not under it, so that it gets the whole height:
```python
COLS, ROWS = 10, 20
CELL = min((W - 2 * M - 120) // COLS, (H - 2 * M) // ROWS)   # 120px at the left is kept for the score
GX = W - M - COLS * CELL                                  # against the right margin
GY = M + (H - 2 * M - ROWS * CELL) // 2
# the HUD is a column at the left margin: label(M, 28, 'SCORE', INK), the score in FM under it at y 46, NEXT under that with its piece drawn from the label's y + 32
# rule() runs from margin to margin and would cross the grid: in the column, draw display.rect_filled(M, y, GX - 16 - M, 1, LOW)
```

Either way:
```python
def block(col, row, colour):                              # one cell, with a 1px gap round it
    display.rrect(GX + col * CELL + 1, GY + row * CELL + 1, CELL - 2, CELL - 2, 3, colour)

display.rect(GX - 2, GY - 2, COLS * CELL + 4, ROWS * CELL + 4, LOW)     # the grid's frame
```

- On this screen a 10 x 20 grid beside the HUD gets 15px cells, which is small: 10 x 16 gets 19px. A 4 x 4 grid under the HUD gets 55px cells.
- The last row ends exactly at `GY + ROWS * CELL`, which is never below `H - M`. If a piece can be seen below the frame, the grid has more rows than were counted in `CELL`.
- A cell smaller than 16px is hard to see and to follow: use fewer rows.
- Settled cells are `INK` or `mix(GND, INK, 150)`, the moving piece is `SIG`, and where it will land is `mix(GND, SIG, 50)`.
App screen (lists, tools, readouts): see "Layout" in "The gotchiOS look". Text follows "Type" there: labels in mono capitals, names in Bungee capitals.

## Common mistakes

| Mistake | Fix |
|---------|-----|
| `import math` / `random` / `json` | Use workarounds above; no `json` even for HTTP bodies |
| Using `str()`, f-strings, `print()` | Use `"%d" % n` formatting |
| Hardcoding 280x240 coordinates | This device is **448x368** — derive from `display.WIDTH`/`HEIGHT` |
| Using a button as a control | Button 1 is Back and Button 2 is voice — build around touch |
| `display.flush_rect(...)` | Doesn't exist — `display.flush()` the whole frame |
| Forgot `display.flush()` | Nothing shows without it |
| Forgot `gc.collect()` | Memory exhaustion after ~60 frames |
| No `time.sleep_ms()` in loop | Watchdog reboot — minimum 33ms |
| Exit on a swipe (`swipe_left` → `system.exit()`) | No gesture closes an app — the Back button does, by itself. Delete the check |
| A close button, or a "swipe left to exit" hint | Not needed — Back closes the app. Hints say "Back" |
| Avoiding `swipe_left` / `swipe_right` as controls | Every swipe belongs to the app — use all four |
| Several screens, no `buttons.back()` | Back closes the whole app from a sub-screen — step one screen back instead |
| `buttons.back()` with no `system.exit()` on the first screen | A tap can no longer close the app — always exit from the first screen |
| A bare `try/except:` in the main loop, or catching `SystemExit` | Swallows the OS's close — catch `Exception`, clean up in `finally` |
| Waiting for `long_press` | Not produced — time `touch.touching()` instead |
| `audio.record()` in the frame loop | Blocking — use `audio.rec_start` + `rec_read_into` |
| Left `http.server` running on exit | Put the main loop in `try` / `finally` (see "Cleaning up on exit") |
| IMU X = up/down | **X = left/right**, Y = forward/back |
| A float given to `display.*` | `TypeError` — wrap positions, sizes and colour parts in `int()` |
| A word in `SG72` or `SG36` | Those two fonts hold numbers only, so nothing is drawn. Use `SG28` or smaller |
| `display.text()` (the 5x7 font) for interface text | Use `display.ftext` with the typefaces |
| `display.circle_filled()` for dots, knobs, balls | Jagged — use `dot()` from the kit |
| A black background, a card, a gradient, a glow, a pill button, a second accent | Not this look: white on the blue ground, ONE accent colour, rules instead of boxes |
| A word drawn in `FB` or `FM` | Those two hold numbers only, so nothing is drawn. Words go in `FT` or `FS` |
| A title in small letters, or a URL in Bungee | Bungee is capitals only: write titles in CAPITALS, and set addresses and codes in `F.SG24` |
| Text in `F.M12`, `F.P16` or anything smaller | Too small to read on the panel: labels are `label()` (18px), sentences are `FP` (24px) |
| A big solid button that outshines the number | The action is `key()`: an outline, filled only while pressed |
| Something drawn at the very edge, or leaving the screen | Nothing nearer than `M` to an edge; `clamp()` what moves, remove it at the field's edge |
| Deleting a colour or font line from the kit | The helpers use them as defaults — keep all of them, delete only unused `def`s |
| Laying a screen out as if it were tall | Only about 172px sit between the strip and the key — add the heights up |
| Redrawing a screen that has not changed | Draw only when something changed, or while something is moving |
| A position that jumps to its new place | Glide it: `x += (target - x) * 0.5` |
| Animating by counting frames | Use the clock: `ease(time.ticks_diff(now, t0) / 400)` |
| Shake or tilt as the only way to do something | Give it a tap that does the same |
| `'press'` for the tap in an app that also uses swipes | Every swipe starts with a press, so both happen — the tap is `'release'` |
| A grid whose cell size was picked first | Work `CELL` out from the space, so every row fits above `H - M` and no cell is tiny |
| A game with several controls and no word about them | Open on a how-to screen, and repeat the controls in the footer |

## Template

The smallest app in the gotchiOS look: the strip, one big number, a rule, the footer. Start here and add the kit helpers the app needs.

```python
import display, touch, time, system, gc

W = display.WIDTH
H = display.HEIGHT
c = display.color
F = display
M = 32                         # the margin and the safe area: nothing is drawn nearer to an edge than this

GND  = c(26, 112, 255)         # the ground: every screen is this blue, edge to edge
INK  = c(248, 248, 240)        # white: numbers, titles, the key
MID  = c(191, 213, 244)        # labels, anything secondary
LOW  = c(71, 140, 252)         # rules, empty ticks, what is switched off
GOOD = c(160, 255, 170)        # status only
BAD  = c(255, 190, 170)
SIG  = c(255, 220, 30)         # this app's ONE accent colour (see the accent table)

# Bungee, the display face. On a device whose firmware does not have it yet,
# Space Grotesk stands in, so the app still runs.
FB = getattr(display, 'BG88', display.SG72)     # the hero number: digits, space and : . - only
FM = getattr(display, 'BG44', display.SG36)     # a second number: digits, space and : . - only
FT = getattr(display, 'BG24', display.SG24)     # titles, names, the word on the key
FS = getattr(display, 'BG18', display.SG18)     # a tight row, a small heading
FL = getattr(display, 'M18', display.P18)       # labels: 18px, so they can be read on the panel
FP = getattr(display, 'P24', display.SG24)      # a sentence

def label(x, y, s, col=MID):            # mono capitals, 18px. Returns the width drawn
    return display.ftext(x, y, s, FL, col, 20)

def rlabel(y, s, col=MID):              # the same, set against the right margin
    display.ftext(W - M - display.fwidth(s, FL, 20), y, s, FL, col, 20)

def rule(y, k=1.0):                     # a hairline across. k 0..1 draws it in from the left
    display.rect_filled(M, y, int((W - 2 * M) * k), 1, LOW)

def strip(name, note, right, col=MID):  # the top of every screen
    x = M + label(M, 28, name, INK)
    if note and x + 14 + display.fwidth('/ ' + note, FL, 20) < W - M - 14 - display.fwidth(right, FL, 20):
        label(x + 14, 28, '/ ' + note)  # the note is left out when there is no room for it
    rlabel(28, right, col)
    rule(62)

def big(y, text, col=INK):              # the hero number, centred. The digits run from y + 24 to y + 91
    display.ftext((W - display.fwidth(text, FB)) // 2, y, text, FB, col)

def foot(left, right='BACK  LEAVE'):    # the bottom line of every screen
    w = label(M, H - M - 20, left)
    if M + w + 20 + display.fwidth(right, FL, 20) <= W - M:
        rlabel(H - M - 20, right)       # left out when the left side needs the room

count = 0
shown = -1

while True:
    g = touch.gesture()             # call it every frame: this is where Back closes the app
    if g == 'press':
        count += 1

    if count != shown:              # a still screen is drawn only when it changes
        shown = count
        display.clear(GND)
        strip('COUNTER', 'TAPS', 'READY')
        big(84, '%02d' % count)
        rule(H - 76)
        foot('TAP  COUNT')
        display.flush()
    time.sleep_ms(33)
```

## Example: app screen

A focus timer: the time as the hero number, a ruler with one tick a minute, one key that fills under the finger, and a screen that powers on and is then drawn only when something changed. Touch does everything; the Back button closes it.

```python
import display, touch, buzzer, time, system, gc

W = display.WIDTH
H = display.HEIGHT
c = display.color
F = display
M = 32                         # the margin and the safe area: nothing is drawn nearer to an edge than this

GND  = c(26, 112, 255)         # the ground: every screen is this blue, edge to edge
INK  = c(248, 248, 240)        # white: numbers, titles, the key
MID  = c(191, 213, 244)        # labels, anything secondary
LOW  = c(71, 140, 252)         # rules, empty ticks, what is switched off
GOOD = c(160, 255, 170)        # status only
BAD  = c(255, 190, 170)
SIG  = c(255, 220, 30)         # this app's ONE accent colour (see the accent table)

# Bungee, the display face. On a device whose firmware does not have it yet,
# Space Grotesk stands in, so the app still runs.
FB = getattr(display, 'BG88', display.SG72)     # the hero number: digits, space and : . - only
FM = getattr(display, 'BG44', display.SG36)     # a second number: digits, space and : . - only
FT = getattr(display, 'BG24', display.SG24)     # titles, names, the word on the key
FS = getattr(display, 'BG18', display.SG18)     # a tight row, a small heading
FL = getattr(display, 'M18', display.P18)       # labels: 18px, so they can be read on the panel
FP = getattr(display, 'P24', display.SG24)      # a sentence

def mix(a, b, t):                       # blend two colours: t = 0 is a, 256 is b
    r = ((a >> 11) * (256 - t) + (b >> 11) * t) >> 8
    g = (((a >> 5) & 63) * (256 - t) + ((b >> 5) & 63) * t) >> 8
    bl = ((a & 31) * (256 - t) + (b & 31) * t) >> 8
    return (r << 11) | (g << 5) | bl

def ease(t):                            # 0..1 in, 0..1 out: quick start, soft landing
    t = 1.0 - min(1.0, max(0.0, t))
    return 1.0 - t * t * t

def hit(p, x, y, w, h):                 # is the finger on this box (with 8px of grace)?
    return p and x - 8 <= p[0] < x + w + 8 and y - 8 <= p[1] < y + h + 8

def label(x, y, s, col=MID):            # mono capitals, 18px. Returns the width drawn
    return display.ftext(x, y, s, FL, col, 20)

def rlabel(y, s, col=MID):              # the same, set against the right margin
    display.ftext(W - M - display.fwidth(s, FL, 20), y, s, FL, col, 20)

def rule(y, k=1.0):                     # a hairline across. k 0..1 draws it in from the left
    display.rect_filled(M, y, int((W - 2 * M) * k), 1, LOW)

def strip(name, note, right, col=MID):  # the top of every screen
    x = M + label(M, 28, name, INK)
    if note and x + 14 + display.fwidth('/ ' + note, FL, 20) < W - M - 14 - display.fwidth(right, FL, 20):
        label(x + 14, 28, '/ ' + note)  # the note is left out when there is no room for it
    rlabel(28, right, col)
    rule(62)

def big(y, text, col=INK):              # the hero number, centred. The digits run from y + 24 to y + 91
    display.ftext((W - display.fwidth(text, FB)) // 2, y, text, FB, col)

def key(y, text, down, note='TAP'):     # THE action: an outlined key, 48 tall. It fills under the finger
    if down:
        display.rrect(M, y, W - 2 * M, 48, 4, INK)
    else:
        display.rrect_line(M, y, W - 2 * M, 48, 4, INK)
        display.rrect_line(M + 1, y + 1, W - 2 * M - 2, 46, 3, INK)
    display.ftext(M + 18, y + (48 - display.fline(FT)) // 2, text, FT, GND if down else INK)
    display.ftext(W - M - 18 - display.fwidth(note, FL, 20), y + 12, note, FL, GND if down else MID, 20)

def foot(left, right='BACK  LEAVE'):    # the bottom line of every screen
    w = label(M, H - M - 20, left)
    if M + w + 20 + display.fwidth(right, FL, 20) <= W - M:
        rlabel(H - M - 20, right)       # left out when the left side needs the room

def ruler(y, n, done, col=SIG):         # progress as n ticks, `done` of them lit. Every fifth is tall
    step = (W - 2 * M - 3) / max(1, n - 1)
    for i in range(n):
        h = 22 if i % 5 == 0 else 12
        display.rect_filled(M + int(i * step), y + 22 - h, 3, h, col if i < done else LOW)

FOCUS = 25 * 60
REST = 5 * 60
KY = H - 118                    # the key

resting = False
total = FOCUS
left = FOCUS
running = False
rounds = 0
tick = time.ticks_ms()
t0 = tick                       # when this phase appeared: the screen powers on from here
last = None
fr = 0

def next_phase():
    global resting, total, left, running, rounds, t0
    if not resting:
        rounds += 1
    resting = not resting
    total = REST if resting else FOCUS
    left = total
    running = False
    t0 = time.ticks_ms()

def draw(down, k):
    col = GOOD if resting else SIG
    display.clear(GND)
    strip('BREAK' if resting else 'FOCUS', 'ROUND %02d' % (rounds + 1),
          'RUNNING' if running else 'PAUSED', col if running else MID)
    big(48, '%02d:%02d' % (left // 60, left % 60), mix(LOW, INK, int(k * 256)))   # the number warms up
    mins = total // 60
    ruler(156, mins + 1, int(((total - left + 59) // 60) * k), col)                # one tick a minute
    label(M, 186, '00')
    rlabel(186, '%02d MIN' % mins)
    rule(H - 134, k)                                                               # the rule draws itself in
    key(KY, 'PAUSE' if running else 'START', down)
    foot('SWIPE UP  SKIP')
    display.flush()

while True:
    g = touch.gesture()
    p = touch.pos()
    now = time.ticks_ms()
    down = bool(hit(p, M, KY, W - 2 * M, 48))

    if g == 'press' and down:
        running = not running
        tick = now
    elif g == 'swipe_up':
        next_phase()

    if running and time.ticks_diff(now, tick) >= 1000:
        tick += 1000
        left -= 1
        if left <= 0:
            next_phase()
            buzzer.tone(880, 40)        # a result, so it may sound

    k = ease(time.ticks_diff(now, t0) / 500)
    sig = (left, running, resting, down)
    if k < 1.0 or sig != last:          # draw while it powers on, or when something changed
        last = sig
        draw(down, k)

    fr += 1
    if fr % 120 == 0:
        gc.collect()
    time.sleep_ms(33)
```

## Example: game

Catch the falling cells. The paddle glides to the finger (or tilt steers it when no finger is down), each cell drags a ghost trail, a catch throws sparks, a miss shakes the screen, and the best score is kept.

```python
import display, touch, imu, audio, time, system, gc

W = display.WIDTH
H = display.HEIGHT
c = display.color
F = display
M = 32                         # the margin and the safe area: nothing is drawn nearer to an edge than this

GND  = c(26, 112, 255)         # the ground: every screen is this blue, edge to edge
INK  = c(248, 248, 240)        # white: numbers, titles, the key
MID  = c(191, 213, 244)        # labels, anything secondary
LOW  = c(71, 140, 252)         # rules, empty ticks, what is switched off
GOOD = c(160, 255, 170)        # status only
BAD  = c(255, 190, 170)
SIG  = c(190, 255, 70)         # lime

# Bungee, the display face. On a device whose firmware does not have it yet,
# Space Grotesk stands in, so the app still runs.
FB = getattr(display, 'BG88', display.SG72)     # the hero number: digits, space and : . - only
FM = getattr(display, 'BG44', display.SG36)     # a second number: digits, space and : . - only
FT = getattr(display, 'BG24', display.SG24)     # titles, names, the word on the key
FS = getattr(display, 'BG18', display.SG18)     # a tight row, a small heading
FL = getattr(display, 'M18', display.P18)       # labels: 18px, so they can be read on the panel
FP = getattr(display, 'P24', display.SG24)      # a sentence

def mix(a, b, t):                       # blend two colours: t = 0 is a, 256 is b
    r = ((a >> 11) * (256 - t) + (b >> 11) * t) >> 8
    g = (((a >> 5) & 63) * (256 - t) + ((b >> 5) & 63) * t) >> 8
    bl = ((a & 31) * (256 - t) + (b & 31) * t) >> 8
    return (r << 11) | (g << 5) | bl

def clamp(v, lo, hi):                   # keep a moving thing inside its field
    return max(lo, min(hi, v))

def label(x, y, s, col=MID):            # mono capitals, 18px. Returns the width drawn
    return display.ftext(x, y, s, FL, col, 20)

def rlabel(y, s, col=MID):              # the same, set against the right margin
    display.ftext(W - M - display.fwidth(s, FL, 20), y, s, FL, col, 20)

def rule(y, k=1.0):                     # a hairline across. k 0..1 draws it in from the left
    display.rect_filled(M, y, int((W - 2 * M) * k), 1, LOW)

def strip(name, note, right, col=MID):  # the top of every screen
    x = M + label(M, 28, name, INK)
    if note and x + 14 + display.fwidth('/ ' + note, FL, 20) < W - M - 14 - display.fwidth(right, FL, 20):
        label(x + 14, 28, '/ ' + note)  # the note is left out when there is no room for it
    rlabel(28, right, col)
    rule(62)

def big(y, text, col=INK):              # the hero number, centred. The digits run from y + 24 to y + 91
    display.ftext((W - display.fwidth(text, FB)) // 2, y, text, FB, col)

def key(y, text, down, note='TAP'):     # THE action: an outlined key, 48 tall. It fills under the finger
    if down:
        display.rrect(M, y, W - 2 * M, 48, 4, INK)
    else:
        display.rrect_line(M, y, W - 2 * M, 48, 4, INK)
        display.rrect_line(M + 1, y + 1, W - 2 * M - 2, 46, 3, INK)
    display.ftext(M + 18, y + (48 - display.fline(FT)) // 2, text, FT, GND if down else INK)
    display.ftext(W - M - 18 - display.fwidth(note, FL, 20), y + 12, note, FL, GND if down else MID, 20)

def foot(left, right='BACK  LEAVE'):    # the bottom line of every screen
    w = label(M, H - M - 20, left)
    if M + w + 20 + display.fwidth(right, FL, 20) <= W - M:
        rlabel(H - M - 20, right)       # left out when the left side needs the room

_seed = time.ticks_us()
def rand(n):
    global _seed
    _seed = (_seed * 1103515245 + 12345) & 0x7FFFFFFF
    return (_seed >> 8) % n

BEST = '/littlefs/config/catch_best.txt'
best = 0
s = system.readfile(BEST)
if s:
    try: best = int(s.strip())
    except Exception: pass

# The field: the game lives inside it and nothing is drawn outside it.
FX0, FX1 = M, W - M
FY0, FY1 = 116, H - M
PY = FY1 - 12               # the paddle sits on the field's floor
px = W / 2
sx = 0.0                    # the tilt, smoothed
drops = []                  # [x, y, speed]
parts = []                  # sparks: [x, y, vx, vy, life]
score = 0
lives = 3
shake = 0
alive = True
fr = 0

def burst(x, y):
    for i in range(8):
        parts.append([x, y, (rand(90) - 45) / 8.0, -rand(60) / 10.0, 9])

while True:
    g = touch.gesture()
    p = touch.pos()

    if not alive:
        display.clear(GND)
        strip('GAME OVER', '', 'BEST %03d' % best)
        big(64, '%03d' % score)
        rule(H - 134)
        key(H - 118, 'AGAIN', bool(p))
        foot('')
        display.flush()
        if g == 'press':
            score = 0; lives = 3; drops = []; parts = []; alive = True
        time.sleep_ms(33)
        continue

    # --- update ---
    if p:
        px += (clamp(p[0], FX0 + 48, FX1 - 48) - px) * 0.5     # glide to the finger, inside the field
    else:
        sx += (imu.accel()[0] - sx) * 0.3                      # no finger down: tilt steers
        px = clamp(px + sx * 24, FX0 + 48, FX1 - 48)
    if fr % max(8, 26 - score // 4) == 0:
        drops.append([FX0 + rand(FX1 - FX0 - 16), FY0 + 36.0, 4.0 + rand(30) / 10.0 + score * 0.05])
    for d in drops[:]:
        d[1] += d[2]
        if d[1] + 16 > PY and abs(d[0] + 8 - px) < 56:
            drops.remove(d)
            score += 1
            burst(d[0] + 8, PY - 6)
        elif d[1] + 16 >= FY1:                  # it reached the floor: gone before it can leave the field
            drops.remove(d)
            lives -= 1
            shake = 8
            if lives <= 0:
                alive = False
                if score > best:
                    best = score
                    system.writefile(BEST, '%d' % best)
                audio.tone(220, 180)            # once, on the result
    ox = oy = 0
    if shake:                                   # a miss shakes the screen, by less than the margin
        ox = rand(shake * 2 + 1) - shake
        oy = rand(shake * 2 + 1) - shake
        shake -= 2

    # --- draw: everything is offset by (ox, oy) ---
    display.clear(GND)
    label(M + ox, 28 + oy, 'SCORE', INK)
    display.ftext(M + ox, 46 + oy, '%03d' % score, FM, INK)
    for i in range(3):
        display.rrect(W - M - 14 - i * 20 + ox, 32 + oy, 14, 14, 3, INK if i < lives else LOW)
    display.rect_filled(M + ox, 108 + oy, W - 2 * M, 1, LOW)
    for d in drops:
        x = int(d[0]) + ox
        y = int(d[1]) + oy
        display.rrect(x, y - 36, 16, 16, 3, mix(GND, SIG, 50))     # two ghosts behind it
        display.rrect(x, y - 18, 16, 16, 3, mix(GND, SIG, 130))
        display.rrect(x, y, 16, 16, 3, SIG)
    for q in parts:
        q[0] += q[2]; q[1] += q[3]; q[3] += 0.5; q[4] -= 1
        if FX0 <= q[0] < FX1 - 4 and FY0 <= q[1] < FY1 - 4:        # sparks die at the field's edge
            display.rect_filled(int(q[0]) + ox, int(q[1]) + oy, 4, 4, mix(GND, INK, q[4] * 28))
    parts = [q for q in parts if q[4] > 0][-24:]
    display.rrect(int(px) - 48 + ox, PY + oy, 96, 12, 3, INK)
    display.flush()

    fr += 1
    if fr % 60 == 0:
        gc.collect()
    time.sleep_ms(33)
```

## Example: HTTP server app

```python
import display, touch, system, http, wifi, time, gc

W = display.WIDTH
H = display.HEIGHT
c = display.color
F = display
M = 32                         # the margin and the safe area: nothing is drawn nearer to an edge than this

GND  = c(26, 112, 255)         # the ground: every screen is this blue, edge to edge
INK  = c(248, 248, 240)        # white: numbers, titles, the key
MID  = c(191, 213, 244)        # labels, anything secondary
LOW  = c(71, 140, 252)         # rules, empty ticks, what is switched off
GOOD = c(160, 255, 170)        # status only
BAD  = c(255, 190, 170)
SIG  = c(255, 220, 30)         # this app's ONE accent colour (see the accent table)

# Bungee, the display face. On a device whose firmware does not have it yet,
# Space Grotesk stands in, so the app still runs.
FB = getattr(display, 'BG88', display.SG72)     # the hero number: digits, space and : . - only
FM = getattr(display, 'BG44', display.SG36)     # a second number: digits, space and : . - only
FT = getattr(display, 'BG24', display.SG24)     # titles, names, the word on the key
FS = getattr(display, 'BG18', display.SG18)     # a tight row, a small heading
FL = getattr(display, 'M18', display.P18)       # labels: 18px, so they can be read on the panel
FP = getattr(display, 'P24', display.SG24)      # a sentence

def label(x, y, s, col=MID):            # mono capitals, 18px. Returns the width drawn
    return display.ftext(x, y, s, FL, col, 20)

def rlabel(y, s, col=MID):              # the same, set against the right margin
    display.ftext(W - M - display.fwidth(s, FL, 20), y, s, FL, col, 20)

def rule(y, k=1.0):                     # a hairline across. k 0..1 draws it in from the left
    display.rect_filled(M, y, int((W - 2 * M) * k), 1, LOW)

def strip(name, note, right, col=MID):  # the top of every screen
    x = M + label(M, 28, name, INK)
    if note and x + 14 + display.fwidth('/ ' + note, FL, 20) < W - M - 14 - display.fwidth(right, FL, 20):
        label(x + 14, 28, '/ ' + note)  # the note is left out when there is no room for it
    rlabel(28, right, col)
    rule(62)

def foot(left, right='BACK  LEAVE'):    # the bottom line of every screen
    w = label(M, H - M - 20, left)
    if M + w + 20 + display.fwidth(right, FL, 20) <= W - M:
        rlabel(H - M - 20, right)       # left out when the left side needs the room

PORT = 8080
hits = 0

def page_home(req):
    global hits
    hits += 1
    return (200, b"<h1>Hello from gotchi</h1>", "text/html")

def page_info(req):
    global hits
    hits += 1
    body = '{"device":"gotchi","hits":%d,"path":"%s"}' % (hits, req["path"])
    return (200, body.encode(), "application/json")

http.server.register("GET", "/", page_home)
http.server.register("GET", "/api/info", page_info)
http.server.start(PORT)

last = None

try:
    while True:
        touch.gesture()
        ip = wifi.ip()
        if (ip, hits) != last:              # a still screen: draw only on change
            last = (ip, hits)
            display.clear(GND)
            strip('SERVER', 'PORT %d' % PORT, 'ONLINE' if ip else 'NO WIFI', GOOD if ip else BAD)
            label(M, 72, 'OPEN IN A BROWSER')
            if ip:                          # an address keeps its small letters: not Bungee
                display.ftext(M, 96, 'http://%s:%d/' % (ip, PORT), F.SG24, INK)
            else:
                display.ftext(M, 96, 'WAITING FOR WIFI', FT, INK)
            rule(138)
            label(M, 152, '01'); display.ftext(M + 48, 150, '/', F.SG20, INK); rlabel(152, 'A PAGE')
            rule(184)
            label(M, 198, '02'); display.ftext(M + 48, 196, '/api/info', F.SG20, INK); rlabel(198, 'JSON')
            rule(230)
            w = display.ftext(M, 236, '%04d' % hits, FM, INK)
            label(M + w + 14, 242, 'REQUESTS')
            label(M + w + 14, 264, 'SERVED')
            rule(H - 76)
            foot('', 'BACK  STOP THE SERVER')
            display.flush()
        time.sleep_ms(100)
        gc.collect()
finally:
    http.server.stop()          # runs however the app ends
```
