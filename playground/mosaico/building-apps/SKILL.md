---
name: gotchi
description: "Write MicroPython apps for a gotchiOS device (mosaico). Use when user mentions gotchi, mosaico, creating, or building an app."
metadata:
  openclaw:
    emoji: "🐾"
---

# gotchiOS — Building Apps (OpenGotchi mosaico)

Write MicroPython apps for a mosaico (Espressif ESP-Mosaico — ESP32-S31, CO5300 QSPI AMOLED **480x480** square, capacitive touch, 2 buttons, BMI270 motion sensor (tilt, shake), ES8311 speaker + mic, battery gauge, WiFi, 16MB flash + PSRAM, plus an optional plug-in camera and an optional robot body).

## Behavior rules

- Focus purely on writing correct app code. The playground handles running and installing the app itself — never ask the user for a device hash, secret, or any connection detail.
- Every app wears the gotchiOS look: the colours, typefaces and layout in "The gotchiOS look". Start from the Template, and do not invent another palette.
- Always include `app_logo_raw` — 1bpp 24x24 pixel icon as base64 (72 bytes raw). Generate one if the user doesn't provide it.
- File naming: `breakout.py` → "breakout", `space_invaders.py` → "space invaders". Prefix `z_` to sort to end.

## Device spec

| | mosaico |
|---|---|
| Display | CO5300 QSPI AMOLED, **480 x 480** square, used in its native orientation |
| Touch | CST9220 capacitive (I2C 0x5A) |
| Buttons | **Button 2** (BOOT) is the **Back** button — it closes the app. **Button 1** (AI) is the voice button. Buttons 3-4 are NOT wired. The POWER button belongs to the system |
| Buzzer | No piezo — `buzzer.tone()` is a soft chime on the speaker; `buzzer.click()` / `buzzer.beep()` are silent |
| Audio | ES8311 codec: speaker + microphone, 16-bit mono PCM |
| Motion | BMI270 accelerometer + gyroscope → `imu`: tilt, shake, turning |
| RTC | **No clock chip.** The time comes from the internet once WiFi is up |
| Power | BQ27220 fuel gauge — battery voltage, percent, charging state. The cell is tiny (65 mAh) |
| Camera | Optional plug-in camera module → `camera` |
| Body | Optional StackChan robot body (head motors, lights, touch pads) → `body` |
| Network | WiFi + MQTT + HTTP client + on-device HTTP server |

## Writing apps — CRITICAL RULES

1. **The Back button closes the app — no gesture does. Do NOT write an exit gesture.**

   Back is Button 2 (BOOT). A tap on it closes the app, and the OS does that by itself: a normal app has no exit code at all. It only has to keep its loop turning.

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

2. **Sleep REQUIRED in every loop:** `time.sleep_ms(33)` minimum. A loop that never sleeps starves the rest of the OS and empties the small battery.

3. **Call `gc.collect()` periodically** in long-running apps.

4. **DO NOT USE:** `str()`, f-strings, `.format()`, `print()`, `open()`, `with`, decorators, `async` / `await`, `yield`. Apps that use them are rejected.

5. **Use `%` formatting:** `"%d" % n` not `str(n)`. `"%s %d" % (a, b)` not f-strings.

6. **Imports go at the top of the file, and only the modules in this document exist.** `math` is available. `random` and `json` are NOT — use the workarounds below.

7. **Display:** 480x480, call `display.flush()` once per frame, `display.clear(color)` before redraw. `display.text(x, y, string, size, color)` — x,y first! **Every number given to `display.*` must be an `int`:** a position, size, radius, colour part or alpha that is a float raises `TypeError` and the app dies. Wrap anything that came from `/`, `math.*`, `imu.*` or a glide in `int()`.

8. **Colors:** Always `display.color(r, g, b)`, never hardcode RGB565. An app's colours come from the kit in the next section: the blue ground `GND`, never a black background.

9. **Never hardcode 480.** Derive from `display.WIDTH` / `display.HEIGHT` so the app also runs on other gotchiOS panels.

10. **Touch is the control; motion is a second one.** Menus, buttons and every choice the user makes work by touch: taps, drags and swipes. The motion sensor (`imu`) may steer a game by tilt or answer a shake; an app that uses it says so on screen, and gives a shake a tap that does the same. Button 2 is the Back button: never read it with `buttons.pressed(2)` and never give it another job. Button 1 (AI) may be offered only as an extra shortcut for something touch already does, never as the only way to play, navigate or confirm.

11. **No clock chip.** Check `rtc.status() == 'synced'` before `rtc.now()`, and draw a "syncing" state until then. `rtc.now()` raises `OSError` before the first sync.

12. **Never use a bare `try: ... except:` in the main loop, and never catch `SystemExit`.** The OS closes an app by raising `SystemExit` — inside `touch.gesture()`, or inside the next `time.sleep_ms()` / `display.flush()` if the app is not reading gestures. A bare `except:` swallows it and the app cannot be closed. Catch `Exception` instead.

13. **Camera and body are optional hardware.** Always check `camera.available()` / `body.available()` and draw a "not connected" state when it is `False`.

14. **Keep files under 15KB.** Larger works but loads from slower PSRAM.

15. **Follow the gotchiOS look.** Every app starts from the kit in the next section and uses its colours, typefaces and layout. White Bungee lettering on the blue ground with ONE accent colour, rules instead of boxes. No black background, no cards, no gradients, no glow, no 5x7 `display.text` for interface text.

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
- **Add the heights up before drawing.** Between the strip's rule (y 62) and the rule above the key (H - 134) there are about 284px. The hero's digits take 67 of them, a second number in `FM` 32, a ruler with its labels 54, a list row 62. Four rows and a hero do not both fit: set the number in `FM` on the margin beside a title, or drop the key and let a tap on a row do its job. A screen with no key ends its content at a rule at H - 76 instead, which leaves 342px: a number beside a title and four rows.
- A list row is 62 tall: its number as a `label()` at the margin (at y + 19), its name in `FT` from x = M + 48 (at y + 15), its state against the right margin, and a `rule()` along its bottom (at y + 61).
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

The screen redraws about 12-15 times a second at best: sending one frame to the panel takes about 25 ms on its own. So:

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
import display, touch, time, system, gc, buttons, buzzer, battery, rtc, math, imu
import audio, http, wifi, mqtt
import camera, body                      # mosaico only, optional hardware

# Display
display.color(r,g,b)  display.clear(c)  display.text(x,y,s,sz,c)
display.rect_filled(x,y,w,h,c)  display.circle_filled(cx,cy,r,c)
display.line(x0,y0,x1,y1,c)  display.flush()
display.rrect(x,y,w,h,r,c)  display.ftext(x,y,s,font,c)  display.jpeg(path,x,y,w,h)

# Input
touch.gesture()  touch.pos()  touch.touching()
buttons.back()  buttons.pressed(1)  buttons.any()

# Motion
imu.accel()->(ax,ay,az) in g   imu.gyro()->(gx,gy,gz)   imu.tilt()->(tx,ty)

# Audio
audio.tone(hz,ms,vol)  audio.play(pcm,rate)  audio.record(ms,rate)

# Network
http.get(url)  http.request(m,url,hdrs,body)  http.server.register(m,path,fn)

# Camera / body
camera.available()  camera.start()  camera.show(x,y,w,h)  camera.snap(path)
body.available()  body.wake()  body.look(yaw,pitch,ms)  body.light(r,g,b)

# System
system.exit()  system.launch(path)  system.readfile(p)  system.writefile(p,d)
rtc.status()  rtc.now()->(y,m,d,h,min,s)  battery.percent()  battery.charging()  time.ticks_ms()
```

## Full API Reference

### display (480x480 RGB565 square)

```python
import display
display.WIDTH                              # 480
display.HEIGHT                             # 480
display.color(r, g, b)                     # RGB888 → RGB565 int
display.clear(color)                       # fill screen
display.pixel(x, y, color)
display.rect(x, y, w, h, color)           # outline
display.rect_filled(x, y, w, h, color)    # filled
display.circle(cx, cy, r, color)          # outline
display.circle_filled(cx, cy, r, color)   # filled
display.line(x0, y0, x1, y1, color)
display.text(x, y, string, size, color)   # x, y first, then string
display.bitmap(x, y, w, h, data, color)   # 1-bit bitmap, MSB first, rows not padded
display.sprite(x, y, w, h, data, transparent_color)  # RGB565 sprite, high byte first
display.gray4(x, y, w, h, data, fg, bg)   # 4bpp grayscale blend bg→fg, 2 px per byte
display.qr(x, y, text, scale, fg, bg)     # → QR side length in modules (0 = encode error)
display.jpeg(path, x, y, w, h)            # JPEG file cropped to fill the box → bool
display.flush()                            # push to screen
display.backlight(0-255)                   # AMOLED brightness
```

Font: built-in 5x7 monospace, for a deliberately pixelated look only; interface text uses the typefaces below. Char advance is `6 * (size + 1)` px and glyph height is `7 * (size + 1)` px — size 0 = 6px wide, 1 = 12px, 2 = 18px, 3 = 24px per char. Only ASCII 32-126 is drawn.

There is **no `display.flush_rect`** — flush the whole frame.

Image data must cover the whole `w x h` it claims: `bitmap` needs `(w*h + 7) // 8` bytes, `sprite` needs `w*h*2`, `gray4` needs `((w + 1) // 2) * h`. Less than that raises `ValueError`. Draw a sprite at its own pixel size, centred — never as `WIDTH` x `HEIGHT`.

`display.jpeg` decodes the file once and then redraws it from memory, so calling it every frame is fine. `w` and `h` must fit on the screen, or it returns `False`.

Centering helper:
```python
def cw(size): return 6 * (size + 1)
def cx(t, size): return max(0, (display.WIDTH - len(t) * cw(size)) // 2)
display.text(cx("HELLO", 2), 40, "HELLO", 2, WHITE)
```

### display — smooth UI layer

Anti-aliased rounded shapes and real typefaces, the same ones the launcher uses. Prefer these over the 5x7 font for anything that is read rather than played.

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

A smooth circle is a rounded square: `display.rrect(cx - r, cy - r, 2 * r, 2 * r, r, color)`. That is `dot()` in the kit.

Centering with a typeface:
```python
def centred(y, text, font, col):
    display.ftext((display.WIDTH - display.fwidth(text, font)) // 2, y, text, font, col)
centred(40, "Hello", display.SG36, WHITE)
```

### touch (CST9220)

```python
import touch
touch.touching()    # bool
touch.pos()         # (x, y) or None — same coordinates as display
touch.gesture()     # one-shot string, clears after read
```

Gestures: `"none"`, `"press"`, `"release"`, `"swipe_up"`, `"swipe_down"`, `"swipe_left"`, `"swipe_right"`.

- All four swipes belong to the app. None of them closes it — the Back button does (see CRITICAL RULE 1).
- There is no long-press gesture. To detect a hold, time `touch.touching()` yourself with `time.ticks_ms()`.
- A swipe is a drag of 40px or more that ends within 800ms. Anything slower or shorter ends as `"release"`.
- **Every touch begins with `"press"`, a swipe too.** An app that acts on `"press"` and also on swipes does two things for one swipe. When a tap and a swipe mean different things, the tap is `"release"`: see "One gesture, one action".
- Swipes wait until they are read. `"press"` and `"release"` do not — a quick tap can come and go between two reads of a slow loop, so keep interactive loops at `time.sleep_ms(33)`.

Tap on an on-screen button:
```python
g = touch.gesture()
p = touch.pos() if g == 'press' else None
if p and bx <= p[0] < bx + bw and by <= p[1] < by + bh:
    pass  # the button was tapped
```

### buttons

```python
import buttons
buttons.back()        # True once for each tap of the Back button — see "The Back button"
buttons.BACK          # 2 — which button is Back
buttons.VOICE         # 1 — which button is the voice (AI) button
buttons.pressed(n)    # n=1-4, returns bool
buttons.any()         # any button pressed?
buttons.which()       # list of pressed button numbers
buttons.count(n)      # total presses of button n so far — never misses a short tap
```

**Button 2 (BOOT) is the Back button. Button 1 is the AI button.** `buttons.pressed(3)` and `buttons.pressed(4)` always return `False`. A number outside 1-4 raises `ValueError`.

Buttons are not a control scheme (CRITICAL RULE 10). Button 2 belongs to Back: read it only through `buttons.back()`. Wire Button 1 to an action only when a tap, drag or swipe already does the same thing, and do not build a game around it.

Edge detection for Button 1:
```python
prev = False
while True:
    cur = buttons.pressed(1)
    if cur and not prev:
        pass  # button 1 just pressed
    prev = cur
    time.sleep_ms(33)
```

### The Back button

- **A tap on Back closes the app.** The OS does it; the app needs no code for it.
- **Holding Back always closes the app**, whatever the app does, so no app can keep the user in.
- No touch gesture closes an app. Do not add an exit swipe or a ✕ close button.

**An app with more than one screen handles Back itself**, so that Back steps one screen back instead of closing everything — a gallery behind a camera, settings behind a game, a detail page behind a list:

```python
if buttons.back():                # True once for each tap
    if screen == 'detail':
        screen = 'list'           # one screen back
    else:
        system.exit()             # on the first screen, Back leaves the app
```

- An app that calls `buttons.back()` is no longer closed by a tap — it decides. Call it once per frame on every screen, and always reach `system.exit()` from the first screen.
- An app with a single screen does not call `buttons.back()` at all.
- A hint that tells the user how to leave says "Back" — `"tap: shoot    Back: exit"` — never "swipe left to exit".

### imu (BMI270 — tilt, shake, turning)

```python
import imu
ax, ay, az = imu.accel()      # g: which way is down, plus any shaking
gx, gy, gz = imu.gyro()       # degrees per second: how fast the device is turning
tx, ty = imu.tilt()           # degrees, worked out from accel()
imu.temperature()             # degrees C inside the chip, warmer than the room
```

Which way the numbers go, with the screen facing you:

```
ax   + right edge lower       - left edge lower
ay   + bottom edge lower      - top edge lower
az   +1 lying flat, screen up     0 standing upright     -1 face down
```

- Lying flat on a table reads about `(0, 0, 1)`. Standing upright reads about `(0, 1, 0)`.
- The readings are fresh 100 times a second, and reading them costs nothing: call `imu.accel()` every frame. Range: 4 g either way, 2000 degrees per second either way.
- **Smooth it.** Raw readings shiver, so glide towards them: `sx += (ax - sx) * 0.25`, and use `sx`.
- **`imu.tilt()` is for showing an angle, not for steering.** `tx` is the lean front-to-back: 0 lying flat, +90 standing upright. `ty` is the lean side-to-side and runs the other way from `ax`: it is positive when the LEFT edge is lower. Steer with `imu.accel()`.
- `gz` is how fast the device is being turned like a dial, flat on the table. `gx` and `gy` are how fast it is tipping.
- Everything from `imu` is a float: wrap it in `int()` before it reaches `display.*`.
- If all three of `imu.accel()` are exactly `0.0`, the sensor is not answering: fall back to touch.

Steer left and right (works lying flat or held upright):
```python
sx += (imu.accel()[0] - sx) * 0.3
player_x = max(30, min(W - 30, player_x + sx * 40))     # int(player_x) when drawing
```

Roll like a marble — the low edge pulls:
```python
ax, ay, az = imu.accel()
vx = (vx + ax * 1.5) * 0.96            # 0.96 is friction
vy = (vy + ay * 1.5) * 0.96
x = max(r, min(W - r, x + vx))
y = max(r, min(H - r, y + vy))
```

Steer up and down. People hold the device leaning back, so `ay` rests somewhere around 0.5, not 0. Measure from where it was when the game began:
```python
ay0 = imu.accel()[1]                    # once, when the game starts
dy = imu.accel()[1] - ay0               # each frame: + is tipped towards the player
```

Shake (roll the dice, shuffle, clear):
```python
ax, ay, az = imu.accel()
if ax * ax + ay * ay + az * az > 2.5 and time.ticks_diff(now, last_shake) > 500:
    last_shake = now
    roll()
```

Face down (pause, mute): `imu.accel()[2] < -0.8`.

Motion is a second control, never the only one for anything the user must choose or confirm (CRITICAL RULE 10). An app steered by tilt says so on its first screen ("tilt to steer"), and offers a tap wherever it offers a shake.

### buzzer

```python
import buzzer
buzzer.tone(freq_hz, duration_ms)   # a soft chime, BLOCKING
buzzer.beep()                       # silent
buzzer.click()                      # silent
buzzer.stop()                       # does nothing
```

Kept so older apps still run. New apps should use `audio`.

### audio (ES8311 codec — speaker + mic)

PCM is always **16-bit signed, mono, little-endian**. Default rate 16000 Hz.

```python
import audio
audio.init()                  # bool — brought up lazily, rarely needed explicitly
audio.ready()                 # bool

# --- speaker ---
audio.play(pcm, rate=16000)   # write PCM bytes → bytes written
audio.tone(freq, ms, vol=70)  # soft chime, BLOCKING → bool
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

Sound rules — gotchiOS is quiet by default:
- **Do not play a sound on taps, swipes or button presses.** Use sound only where it tells the user something: an alert, a timer ending, a result.
- `audio.tone` is one soft chime that fades in and dies away, not a square-wave beep. It blocks for its whole length, so keep it off the frame path or keep it short.

Recorder notes:
- The codec runs at 16 kHz and the recorder halves that, so **the ring is always 8 kHz** whatever `rate` you pass. Size `ring_secs` against 8 kHz.
- `ulaw=True` stores G.711 mu-law (1 byte/sample instead of 2) — half the byte rate, telephony speech quality. 8 kHz mu-law = 8 KB/s.
- The recorder runs on its own task, so `rec_read_into` never blocks the UI. Poll `rec_level()` each frame to animate a waveform.
- **Always `audio.rec_stop()` (or `audio.mic_close()`) before leaving the app.**

Never call `audio.record()` or `audio.tone()` on the frame path — they block. Use the recorder ring plus `rec_read_into` for anything longer than a chime.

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
status, body = http.put_stream(url, parts, headers=None, timeout_ms=60000)
http.put_close()
```

HTTPS works out of the box (ESP-IDF cert bundle). `status` is `0` on transport failure. `headers` is a dict of str → str. Client buffers live on the system heap, not the app's small GC heap. There is **no `json` module** — build request bodies with `%` formatting and pull fields out of the response bytes with `find()`/slicing.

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

### camera (optional plug-in module)

A camera module plugs into the device's left slot. It can be plugged in or pulled out while the app runs, so ask before every use.

```python
import camera
camera.available()        # True when a camera is plugged in right now
camera.status()           # one line for the screen: "no camera", "camera ready", "camera on", or what went wrong
camera.start()            # turn it on → True when it is running
camera.show(x, y, w, h)   # draw the live picture into that box → True when a frame was drawn
camera.snap(path)         # save a JPEG photo → its size in bytes, 0 on failure
camera.stop()             # turn it off
```

- `camera.show` only draws into the frame — call `display.flush()` as usual.
- The picture is always the right way up and is cropped, never stretched, to the box.
- If `camera.show` returns `False` a few frames in a row, the module was most likely pulled out: `camera.stop()` and go back to waiting for `camera.available()`.
- `camera.snap` creates the folder if needed. Save photos under `/littlefs/photos/`. Storage is small (under 2 MB for everything), so keep few photos and offer a way to delete them with `system.remove(path)`.
- Show a saved photo with `display.jpeg(path, x, y, w, h)`.
- The OS turns the camera off when the app closes, so a camera app needs no exit code for it.

### body (optional StackChan robot body)

The pet can sit on a robot body: a head that turns and nods, lights, and touch pads on the head.

```python
import body
body.available()              # True when a body is attached
body.status()                 # one line for the screen, e.g. "body awake · 3.9 V", or what is wrong
body.wake()                   # power the motors up → True when they answer. The head stays limp
body.look(yaw, pitch, ms=400) # turn the head over ms milliseconds → True when the body took it
body.where()                  # (yaw, pitch) right now — also when the head is moved by hand
body.reach()                  # (yaw_min, yaw_max, pitch_min, pitch_max) — how far it can turn
body.sleep()                  # let go at once; the head can be moved by hand
body.light(r, g, b)           # all lights to one colour, 0-255 each → bool
body.touched()                # touch pads being touched, one bit each (0 = none)
```

- Angles are degrees in the pet's own directions: positive yaw is the pet's left, positive pitch is up.
- **Read `body.reach()` and stay inside it.** Do not assume the limits; the body keeps every move inside its reach anyway.
- Call `body.wake()` once before the first `body.look()`.
- The motors let go a moment after each move, so the head can always be moved by hand and `body.where()` reads where it ended up.
- Move gently: use 300 ms or more per move, and do not send a new `body.look()` every frame.
- **On exit: `body.light(0, 0, 0)` then `body.sleep()`**, in a `finally` (see "Cleaning up on exit").

```python
if body.available() and body.wake():
    r = body.reach()
    mid = (r[2] + r[3]) / 2
    body.look(r[0] / 2, mid, 600)     # look halfway to one side
```

### battery

```python
import battery
battery.voltage()    # float volts
battery.percent()    # int 0-100
battery.charging()   # bool — current is flowing into the cell
```

### rtc (no clock chip — internet time)

```python
import rtc
rtc.status()         # 'synced', 'syncing' (network up, fetching) or 'not synced' (no network)
rtc.synced()         # bool
year, mon, day, hrs, mins, secs = rtc.now()   # raises OSError until the first sync
```

The device shows no time it cannot vouch for. Until `rtc.status()` is `'synced'`, show dashes with "SYNCING TIME" or "TIME NOT SYNCED" instead of digits.

```python
synced = False
if rtc.status() == 'synced':
    try:
        year, mon, day, hrs, mins, secs = rtc.now()
        synced = True
    except Exception:
        pass
```

### time

```python
import time
time.sleep(seconds)          # float
time.sleep_ms(ms)            # int
time.ticks_ms()              # monotonic ms
time.ticks_us()              # monotonic us
time.ticks_diff(a, b)        # a - b
```

### system

```python
import system
system.exit()                               # back to launcher
system.launch("/littlefs/apps/x.py")        # switch to another app
system.listdir("/littlefs/apps")            # list filenames — raises OSError if the folder is missing
system.readfile("/littlefs/data/x.txt")     # read text file (max 4KB) → str or None
system.readbytes("/littlefs/data/x.bin")    # read binary (max 256KB) → bytes or None
system.writefile("/littlefs/data/x.txt", "data")  # write file → bool
system.remove("/littlefs/data/x.txt")       # delete a file → bool
```

`readbytes` at 256KB covers RGB565 sprite sheets up to 256x256 — big enough to stream animation frames off flash.

### wifi

```python
import wifi
wifi.status()          # "connected" | "connecting" | "disconnected" | "ap_portal" | "off"
wifi.ip()              # "192.168.1.42" or None
wifi.ap_ssid()         # name of the setup network while WiFi setup is open, else None
wifi.send("msg")       # send to WebSocket clients → bool
wifi.recv()            # receive WebSocket message → str or None
wifi.notify_count()    # unread notification count
wifi.notifications()   # list of {"title":..., "body":..., "time":...}
wifi.forget()          # forget the saved network and reboot
wifi.clear_creds()     # erase WiFi credentials
```

Always check `wifi.status() == "connected"` before any `http.*` call, and draw a fallback state when it isn't. Never call `wifi.forget()` or `wifi.clear_creds()` unless the user asked for an app that resets WiFi.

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

### math

```python
import math
math.pi
math.sin(a)          # also cos, tan, atan2(y, x)
math.sqrt(x)         # also floor, ceil, fabs, pow
```

Angles are radians. Floats are single precision — fine for graphics, not for money.

### gc

```python
import gc
gc.collect()    # run garbage collector
```

## Cleaning up on exit

The OS closes the app from the middle of its main loop, by raising `SystemExit`. An app that leaves something running — the HTTP server, the recorder, the body's motors or lights — puts its main loop inside `try` / `finally`, so the clean-up runs on every way out: a tap on Back, a hold, or the app's own `system.exit()`.

```python
def cleanup():
    http.server.stop()

try:
    while True:
        g = touch.gesture()
        # ... update, draw ...
        display.flush()
        time.sleep_ms(33)
finally:
    cleanup()
```

Use `finally`, never `except` — the `SystemExit` has to keep going. Apps that only draw and read input do not need this, and neither does the camera (the OS turns it off).

## No `random` / `json` modules — workarounds

Random numbers:
```python
_seed = time.ticks_us()
def rand(n):
    global _seed
    _seed = (_seed * 1103515245 + 12345) & 0x7FFFFFFF
    return _seed % n
```

Read one string field out of a JSON response without `json`:
```python
def jstr(blob, name):
    key = b'"' + name + b'":"'
    i = blob.find(key)
    if i < 0: return None
    i += len(key)
    j = blob.find(b'"', i)
    if j < 0: return None
    return blob[i:j].decode()

status, body = http.get(url)
if status == 200:
    title = jstr(body, b"title")
```

Points on a circle (use `math`, no lookup table needed):
```python
x = cx + int(math.cos(angle) * radius)
y = cy + int(math.sin(angle) * radius)
```

## Persistence

```python
# Save high score
system.writefile('/littlefs/config/myapp_best.txt', "%d" % score)

# Load high score
s = system.readfile('/littlefs/config/myapp_best.txt')
if s:
    try: best = int(s.strip())
    except Exception: best = 0
```

Files persist across reboots. Write only under `/littlefs/config/` (settings, scores) or `/littlefs/data/` (app data). Keep filenames short and unique.

## Game patterns

Pick the control from what the player does — always touch, never buttons:

| The player... | Control |
|---|---|
| Steers, aims, moves a paddle or ship | Follow the finger with `touch.pos()` |
| Has one thing to do: fire, jump, flap, next | Tap — `'press'` |
| Taps for one thing and swipes for another (turn and move) | The tap is `'release'`, never `'press'` — see "One gesture, one action" |
| Rolls a ball, balances, steers by leaning the device | Tilt — `imu.accel()`, see `imu` |
| Rolls dice, shuffles, clears | Shake, and a tap that does the same — see `imu` |
| Moves one step in a direction (2048, snake, sliding puzzle, maze) | Swipes in all four directions — see "Swipe games" |
| Leaves the game | The Back button — nothing to write |
| Holds to charge or accelerate | Time `touch.touching()` |

Steer with the finger, and let the piece glide to it:
```python
p = touch.pos()
if p:
    player_x += (p[0] - player_x) * 0.5    # glide to the finger; int(player_x) when drawing
    # or: player_x += 6 if p[0] > W // 2 else -6   # left half / right half
```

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

All four swipes reach the app and none of them closes it, so a swipe game reads them directly:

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

The player leaves with the Back button. No wrapper around `touch.gesture()`, no ✕ close button, no exit swipe.

### Game feel

What makes a game feel alive here costs a few lines each. "Example: game" has all of them:

- The player's piece **glides** to the finger instead of snapping to it.
- A hit throws square **sparks**. A miss **shakes** the screen.
- Moving pieces leave a **ghost trail**: two dimmer copies behind them, in `mix(GND, SIG, 130)` and `mix(GND, SIG, 50)`.
- The score is in `FM` with its leading zeros, and lives are square cells.
- Game over is the score as the hero (`big()`), the best as the state word, and a key that says `AGAIN`.
- The game stays inside its field: the paddle is clamped to it, a piece is removed when it reaches the floor, sparks die at its edge.
- Pieces are small rounded squares (`display.rrect(x, y, 16, 16, 3, col)`) and `dot()`s, in `INK` and `SIG` only, on the blue ground.

Power-ups:
```python
pups = []  # [x, y, type, spawn_time]

if ri(0, 99) < 18:  # 18% drop rate
    pups.append([x, y, ri(0, 4), now])

pups = [p for p in pups if time.ticks_diff(now, p[3]) < 8000]
for p in pups:
    p[1] += 3

for p in pups[:]:
    if abs(p[0] - player_x) < 16 and abs(p[1] - player_y) < 16:
        activate_powerup(p[2])
        pups.remove(p)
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

Sound design — sparingly, and only for results:
```python
audio.volume(60)            # set once at startup
audio.tone(880, 60)         # level up, power-up collected
audio.tone(220, 180)        # game over — call it once, not every frame
```

No sounds for moving, firing or tapping.

## Screen layouts

Full-screen game:
```
+----------------- 480 ------------------+
| SCORE + the score in FM     lives  | 108px HUD
+----------------------------------------+
|                                        |
|       THE FIELD, inside the margin     | 332px
|            416 x 332                   |
|                                        |
+----------------------------------------+
```

Grid game (falling blocks, 2048, snake, a board). **Work the cell size out from the space; never choose it first.** A cell chosen first either pushes the last rows off the bottom of the screen or leaves the grid tiny.

A grid that is square or wide goes under the HUD, inside the field:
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

- On this screen a 10 x 20 grid beside the HUD gets 20px cells, and a 4 x 4 grid under it gets 83px cells.
- The last row ends exactly at `GY + ROWS * CELL`, which is never below `H - M`. If a piece can be seen below the frame, the grid has more rows than were counted in `CELL`.
- A cell smaller than 16px is hard to see and to follow: use fewer rows.
- Settled cells are `INK` or `mix(GND, INK, 150)`, the moving piece is `SIG`, and where it will land is `mix(GND, SIG, 50)`.
App screen (lists, tools, readouts): see "Layout" in "The gotchiOS look".

Layout rules:
- The top band (title, status) stays at the top; the bottom band (buttons, hints, page dots) is placed from `H`, not from the top.
- Widths follow the screen: cards span `W - 2 * margin`, grids fit as many columns as they can.
- A composition that sits mid-screen (a face, an empty-state message) stays together and is centred.
- Keep a 16-20px margin from every edge. Make touch targets 48px or taller.
- Text follows "Type" in "The gotchiOS look": labels in mono capitals, names in Bungee capitals.

## Common mistakes

| Mistake | Fix |
|---------|-----|
| `import random` / `json` | Don't exist — use the workarounds above. `math` is fine |
| Using `str()`, f-strings, `.format()`, `print()` | Use `"%d" % n` formatting |
| Hardcoding 448x368 or 280x240 coordinates | This device is **480x480** — derive from `display.WIDTH`/`HEIGHT` |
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
| Redrawing a screen that has not changed | Draw only when something changed, or while something is moving |
| A position that jumps to its new place | Glide it: `x += (target - x) * 0.5` |
| Animating by counting frames | Use the clock: `ease(time.ticks_diff(now, t0) / 400)` |
| Steering with `imu.tilt()[1]` | It runs backwards (positive = left edge lower). Steer with `imu.accel()[0]` |
| Shake or tilt as the only way to do something | Give it a tap that does the same |
| `'press'` for the tap in an app that also uses swipes | Every swipe starts with a press, so both happen — the tap is `'release'` |
| A grid whose cell size was picked first | Work `CELL` out from the space, so every row fits above `H - M` and no cell is tiny |
| A game with several controls and no word about them | Open on a how-to screen, and repeat the controls in the footer |
| Using buttons 3-4 | Only **Buttons 1 and 2** are wired |
| Exit on a swipe (`swipe_left` → `system.exit()`) | No gesture closes an app — the Back button does, by itself. Delete the check |
| A ✕ close button, or a "swipe left to exit" hint | Not needed — Back closes the app. Hints say "Back" |
| Avoiding `swipe_left` / `swipe_right` as controls | Every swipe belongs to the app — use all four |
| `buttons.pressed(2)` as a control | Button 2 is Back and closes the app — read it only through `buttons.back()` |
| Several screens, no `buttons.back()` | Back closes the whole app from a sub-screen — step one screen back instead |
| `buttons.back()` with no `system.exit()` on the first screen | A tap can no longer close the app — always exit from the first screen |
| Buttons as the only way to play, navigate or confirm | Touch must do everything; a button is an optional shortcut |
| Waiting for `long_press` | Not produced on this device — time `touch.touching()` instead |
| A bare `try/except:` in the main loop, or catching `SystemExit` | Swallows the OS's close — catch `Exception`, clean up in `finally` |
| `rtc.now()` without checking `rtc.status()` | Raises `OSError` before the first time sync |
| `buzzer.click()` for feedback | Silent here. gotchiOS does not click on taps |
| `display.flush_rect(...)` | Doesn't exist — `display.flush()` the whole frame |
| Forgot `display.flush()` | Nothing shows without it |
| Forgot `gc.collect()` | Memory runs out in long sessions |
| No `time.sleep_ms()` in loop | Starves the OS — minimum 33ms |
| `audio.record()` in the frame loop | Blocking — use `audio.rec_start` + `rec_read_into` |
| Left `http.server` / recorder / body running on exit | Put the main loop in `try` / `finally` (see "Cleaning up on exit") |
| Using `camera` / `body` without checking | Check `available()` first and draw a "not connected" state |
| Drawing a sprite stretched to the screen | Draw it at its own size, centred — short data raises `ValueError` |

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
        big(136, '%02d' % count)
        rule(H - 76)
        foot('TAP  COUNT')
        display.flush()
    time.sleep_ms(33)
```

## Example: app screen

A focus timer: the time as the hero number, a ruler with one tick a minute, one key that fills under the finger, and a screen that powers on and is then drawn only when something changed. Button 1 is a shortcut for the key.

```python
import display, touch, buttons, audio, time, system, gc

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
prev1 = False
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
    big(76, '%02d:%02d' % (left // 60, left % 60), mix(LOW, INK, int(k * 256)))   # the number warms up
    mins = total // 60
    ruler(220, mins + 1, int(((total - left + 59) // 60) * k), col)                # one tick a minute
    label(M, 250, '00')
    rlabel(250, '%02d MIN' % mins)
    rule(H - 134, k)                                                               # the rule draws itself in
    key(KY, 'PAUSE' if running else 'START', down)
    foot('SWIPE UP  SKIP')
    display.flush()

while True:
    g = touch.gesture()
    p = touch.pos()
    now = time.ticks_ms()
    down = bool(hit(p, M, KY, W - 2 * M, 48))

    b1 = buttons.pressed(1)             # shortcut: Button 1 does what the key does
    if (g == 'press' and down) or (b1 and not prev1):
        running = not running
        tick = now
    elif g == 'swipe_up':
        next_phase()
    prev1 = b1

    if running and time.ticks_diff(now, tick) >= 1000:
        tick += 1000
        left -= 1
        if left <= 0:
            next_phase()
            audio.tone(660, 180)        # a result, so it may sound
            audio.tone(880, 260)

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

Catch the falling cells. The paddle glides to the finger, each cell drags a ghost trail, a catch throws sparks, a miss shakes the screen, and the best score is kept.

```python
import display, touch, audio, time, system, gc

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
        big(100, '%03d' % score)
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

## Example: tilt

A spirit level on a crosshair: the bubble floats to the high side as the device is tilted, and the angle reads out under it.

```python
import display, touch, imu, time, system, gc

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
SIG  = c(130, 255, 210)        # mint

# Bungee, the display face. On a device whose firmware does not have it yet,
# Space Grotesk stands in, so the app still runs.
FB = getattr(display, 'BG88', display.SG72)     # the hero number: digits, space and : . - only
FM = getattr(display, 'BG44', display.SG36)     # a second number: digits, space and : . - only
FT = getattr(display, 'BG24', display.SG24)     # titles, names, the word on the key
FS = getattr(display, 'BG18', display.SG18)     # a tight row, a small heading
FL = getattr(display, 'M18', display.P18)       # labels: 18px, so they can be read on the panel
FP = getattr(display, 'P24', display.SG24)      # a sentence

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

def foot(left, right='BACK  LEAVE'):    # the bottom line of every screen
    w = label(M, H - M - 20, left)
    if M + w + 20 + display.fwidth(right, FL, 20) <= W - M:
        rlabel(H - M - 20, right)       # left out when the left side needs the room

CX, CY, R = W // 2, 200, 120
sx = sy = 0.0
fr = 0

while True:
    touch.gesture()
    ax, ay, az = imu.accel()
    sx += (ax - sx) * 0.25              # smooth the sensor, or the bubble shivers
    sy += (ay - sy) * 0.25
    deg = (sx * sx + sy * sy) ** 0.5 * 57.3
    flat = deg < 1.5
    # ax grows as the right edge drops, ay as the bottom edge drops: a bubble
    # floats the other way, towards the high side. clamp() keeps it on the crosshair.
    bx = CX - int(clamp(sx * 2.5, -1.0, 1.0) * (R - 20))
    by = CY - int(clamp(sy * 2.5, -1.0, 1.0) * (R - 20))

    display.clear(GND)
    strip('LEVEL', '', 'FLAT' if flat else 'TILTED', GOOD if flat else SIG)
    display.rect_filled(CX - R, CY, 2 * R, 1, LOW)          # crosshair
    display.rect_filled(CX, CY - R, 1, 2 * R, LOW)
    for i in range(-6, 7):                                  # a tick every 20px along both axes
        display.rect_filled(CX + i * 20, CY - 4, 1, 9, MID if i else INK)
        display.rect_filled(CX - 4, CY + i * 20, 9, 1, MID if i else INK)
    dot(CX, CY, 24, MID)                                    # the target ring
    dot(CX, CY, 22, GND)
    dot(bx, by, 16, GOOD if flat else SIG)
    rule(H - 142)
    t = '%04.1f' % min(99.9, deg)
    w = display.ftext(M, H - 136, t, FM, INK)
    label(M + w + 12, H - 124, 'DEG')
    rlabel(H - 128, 'X %+.2f' % sx)
    rlabel(H - 102, 'Y %+.2f' % sy)
    foot('')
    display.flush()

    fr += 1
    if fr % 60 == 0:
        gc.collect()
    time.sleep_ms(33)
```

## Example: camera viewfinder

```python
import display, touch, buttons, system, time, gc, camera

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

BX, BY = M, 78                      # the picture
BW, BH = W - 2 * M, H - 134 - 16 - 78
KY = H - 118

live = False
misses = 0
next_look = 0
shots = 0
note = ''
prev = False
fr = 0

while True:
    now = time.ticks_ms()
    g = touch.gesture()             # Back closes the app; the OS turns the camera off
    p = touch.pos()
    down = bool(hit(p, M, KY, W - 2 * M, 48))

    cur = buttons.pressed(1)        # shortcut: Button 1 does what the key does
    shoot = (cur and not prev) or (g == 'press' and down)
    prev = cur

    # No camera yet: look for one a few times a second.
    if not live and time.ticks_diff(now, next_look) >= 0:
        next_look = now + 700
        if camera.available():
            live = camera.start()
            misses = 0

    display.clear(GND)
    strip('CAMERA', '%03d SHOTS' % shots, 'LIVE' if live else 'NO CAMERA', SIG if live else MID)
    if live:
        if camera.show(BX, BY, BW, BH):
            misses = 0
            if shoot:
                shots += 1
                size = camera.snap('/littlefs/photos/img_%04d.jpg' % shots)
                note = 'SAVED' if size else 'NOT SAVED'
        else:
            misses += 1
            if misses >= 3:             # pulled out, most likely
                camera.stop()
                live = False
        rule(H - 134)
        key(KY, 'SHOOT', down)
    else:
        display.rrect_line(BX, BY, BW, BH, 4, LOW)
        display.ftext(M + 20, BY + 24, 'NO CAMERA', FT, INK)
        display.ftext(M + 20, BY + 62, camera.status(), FP, MID)
        rule(H - 134)
    foot(note)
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
    return (200, b"<h1>Hello from mosaico</h1>", "text/html")

def page_info(req):
    global hits
    hits += 1
    body = '{"device":"mosaico","hits":%d,"path":"%s"}' % (hits, req["path"])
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
            label(M, 76, 'OPEN IN A BROWSER')
            if ip:                          # an address keeps its small letters: not Bungee
                display.ftext(M, 104, 'http://%s:%d/' % (ip, PORT), F.SG24, INK)
            else:
                display.ftext(M, 104, 'WAITING FOR WIFI', FT, INK)
            rule(148)
            label(M, 166, '01'); display.ftext(M + 48, 164, '/', F.SG20, INK); rlabel(166, 'A PAGE')
            rule(204)
            label(M, 222, '02'); display.ftext(M + 48, 220, '/api/info', F.SG20, INK); rlabel(222, 'JSON')
            rule(260)
            w = display.ftext(M, 270, '%04d' % hits, FM, INK)
            label(M + w + 14, 278, 'REQUESTS')
            label(M + w + 14, 302, 'SERVED')
            rule(H - 76)
            foot('', 'BACK  STOP THE SERVER')
            display.flush()
        time.sleep_ms(100)
        gc.collect()
finally:
    http.server.stop()          # runs however the app ends
```
