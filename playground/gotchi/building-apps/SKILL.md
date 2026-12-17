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

7. **Colors:** Always `display.color(r, g, b)`, never hardcode RGB565. AMOLED blacks are true black — `display.color(0,0,0)` costs no power, so dark UIs are cheap.

8. **Never hardcode 448/368.** Derive from `display.WIDTH` / `display.HEIGHT` so the app also runs on smaller gotchiOS panels.

9. **No button is a control.** Button 1 is the Back button and Button 2 is the voice button — never read either with `buttons.pressed()`. Design input around touch + gestures + IMU.

10. **Keep files under 15KB.** Larger works but loads from slower PSRAM.

11. **Never use a bare `try: ... except:` in the main loop, and never catch `SystemExit`.** The OS closes an app by raising `SystemExit` — inside `touch.gesture()`, or inside the next `time.sleep_ms()` / `display.flush()` if the app is not reading gestures. A bare `except:` swallows it and the app cannot be closed. Catch `Exception` instead.

12. **Follow the gotchiOS look.** Every app starts from the kit in the next section and uses its colours, typefaces and layout. No other palette, no 5x7 `display.text` for interface text, no jagged `display.circle_filled` where `dot()` belongs.

## The gotchiOS look — every app wears it

gotchiOS has one visual language: the one its home screen and built-in apps use. An app that follows it looks like part of the device. It comes down to five ideas:

1. **Black first.** The screen is pure black (`BG`); on this AMOLED black pixels are switched off. Content is light on black, and cards are only a little lighter than black. Never fill the screen with a bright or coloured background.
2. **One accent.** An app has ONE accent colour and spends it on the one thing that matters on each screen: the ring round the main number, the primary button, the selected item. Everything else is the neutrals. `OK` / `WARN` / `CRIT` are for status, not decoration.
3. **Type carries the screen.** One hero per screen (a big number or a short title), then quiet labels. Always the typefaces (`display.ftext`), never the 5x7 pixel font.
4. **Round and smooth.** Cards, buttons, bars and circles are drawn with `display.rrect*`, which is anti-aliased. `display.circle_filled`, `display.circle` and `display.line` have jagged edges: draw circles with `dot()` from the kit, and keep `rect_filled` for 1px rules.
5. **It moves.** A value glides to its new place, a pressed button gives way, things arrive with an ease. Nothing blinks and nothing jumps.

### The kit — the top of every app

Start every app with this block. The neutrals stay exactly as they are. Set the four accent lines from the accent table. Delete the helpers and colours the app does not use (files must stay under 15KB), and do not rename what is left. There is no `math` module, so `ring()` brings its own `sin_d()`.

```python
import display, touch, time, system, gc

W = display.WIDTH
H = display.HEIGHT
c = display.color
F = display

# Neutrals: the same in every app.
BG   = c(0, 0, 0)          # the screen. Pure black = pixels off
SF1  = c(20, 22, 28)       # cards
SF2  = c(29, 32, 40)       # chips, tracks, anything raised
HAIR = c(42, 46, 56)       # 1px borders and dividers
TX1  = c(242, 244, 248)    # main text
TX2  = c(154, 161, 175)    # labels
TX3  = c(92, 99, 112)      # hints, disabled
OK   = c(52, 211, 153)     # status only
WARN = c(251, 191, 36)
CRIT = c(248, 113, 113)
# This app's ONE accent: four lines from the accent table.
ACC  = c(167, 139, 250)    # the accent
ACC2 = c(124, 58, 237)     # its deep end, for gradients
ACS  = c(196, 181, 253)    # its soft end, for text on a tint
ONA  = TX1                 # text on an accent fill

def mix(a, b, t):                       # blend two colours: t = 0 is a, 256 is b
    r = ((a >> 11) * (256 - t) + (b >> 11) * t) >> 8
    g = (((a >> 5) & 63) * (256 - t) + ((b >> 5) & 63) * t) >> 8
    bl = ((a & 31) * (256 - t) + (b & 31) * t) >> 8
    return (r << 11) | (g << 5) | bl

def ease(t):                            # 0..1 in, 0..1 out: quick start, soft landing
    t = 1.0 - min(1.0, max(0.0, t))
    return 1.0 - t * t * t

def dot(x, y, r, col):                  # a smooth filled circle
    display.rrect(x - r, y - r, 2 * r, 2 * r, r, col)

def glow(x, y, r, col):                 # soft halo on black. Draw it BEFORE what sits on it
    for i in range(4):
        dot(x, y, r - i * r // 5, mix(BG, col, 14 + i * 16))

def centred(y, s, font, col, trk=0):
    display.ftext((W - display.fwidth(s, font, trk)) // 2, y, s, font, col, trk)

def hit(p, x, y, w, h):                 # is the finger on this box (with 8px of grace)?
    return p and x - 8 <= p[0] < x + w + 8 and y - 8 <= p[1] < y + h + 8

def header(eyebrow, title, chip=None):  # the top of every screen
    dot(24, 15, 3, ACC)
    display.ftext(36, 9, eyebrow, F.P12, TX2, 26)
    display.ftext(20, 38, title, F.SG24, TX1)
    if chip:
        w = display.fwidth(chip, F.P13) + 22
        display.rrect(W - 20 - w, 40, w, 26, 13, SF2)
        display.ftext(W - 9 - w, 45, chip, F.P13, TX2)

def card(x, y, w, h):
    display.rrect(x, y, w, h, 18, SF1)
    display.rrect_line(x, y, w, h, 18, HAIR)

def button(x, y, w, h, label, down, kind=0):    # kind: 0 quiet, 1 primary, 2 tinted
    if down:
        x += 2; y += 2; w -= 4; h -= 4
    r = min(18, h // 2)
    col = TX1
    if kind == 1:
        display.rrect_grad(x, y, w, h, r, ACC, ACC2)
        col = ONA
    elif kind == 2:
        display.rrect(x, y, w, h, r, mix(BG, ACC, 40))
        display.rrect_line(x, y, w, h, r, mix(BG, ACC, 90))
        col = ACS
    else:
        display.rrect(x, y, w, h, r, SF2 if down else SF1)
        display.rrect_line(x, y, w, h, r, HAIR)
    display.ftext(x + (w - display.fwidth(label, F.P16)) // 2,
                  y + (h - display.fline(F.P16)) // 2, label, F.P16, col)

def bar(x, y, w, frac, col):            # progress bar, frac 0..1
    display.rrect(x, y, w, 8, 4, SF2)
    f = int(w * min(1.0, max(0.0, frac)))
    if f >= 8:
        display.rrect(x, y, f, 8, 4, col)

def sin_d(d):                           # sine of an angle in degrees (there is no math module)
    d %= 360
    s = 1.0
    if d > 180:
        d -= 180
        s = -1.0
    p = d * (180 - d)
    return s * 4.0 * p / (40500 - p)

def ring(x, y, r, th, frac, col):       # progress ring, frac 0..1, from the top. Clears its inside
    dot(x, y, r, SF2)
    dot(x, y, r - th, BG)
    m = r - th // 2
    n = int(19 * m / th)
    for i in range(int(n * min(1.0, max(0.0, frac))) + 1):
        a = i * 360.0 / n
        dot(x + int(sin_d(a) * m), y - int(sin_d(a + 90) * m), th // 2, col)
```

### The accent — pick ONE, by what the app is about

| Accent | For | `ACC` | `ACC2` | `ACS` | `ONA` |
|---|---|---|---|---|---|
| violet | the default: tools, AI, music, anything else | `c(167, 139, 250)` | `c(124, 58, 237)` | `c(196, 181, 253)` | `TX1` |
| sky | weather, water, time, travel, calm | `c(56, 189, 248)` | `c(2, 132, 199)` | `c(125, 211, 252)` | `BG` |
| mint | health, habits, money, growth | `c(52, 211, 153)` | `c(5, 150, 105)` | `c(110, 231, 183)` | `BG` |
| amber | focus, timers, energy, food | `c(251, 191, 36)` | `c(217, 119, 6)` | `c(252, 211, 77)` | `BG` |
| coral | heart, alerts, action games | `c(248, 113, 113)` | `c(220, 38, 38)` | `c(252, 165, 165)` | `TX1` |
| pink | pets, social, fun | `c(244, 114, 182)` | `c(219, 39, 119)` | `c(249, 168, 212)` | `TX1` |

- A tint of the accent is `mix(BG, ACC, 40)` for the fill and `mix(BG, ACC, 90)` for its border, with `ACS` text on it. `button(..., kind=2)` does this.
- A game may colour its pieces with the status colours and the other accents' `ACC` values (rows of bricks, kinds of enemy). Its score, buttons and menus still use the one accent.
- Do not invent colours outside this section. Dark saturated colours shimmer on this panel, and a second accent makes the screen look like a demo.

### Type

| Role | Font | Line height | Colour |
|---|---|---|---|
| Hero number | `F.SG72` (**digits and `:` only**) | 93 | `TX1` |
| Big number | `F.SG36` (**digits, space and `: . + - A P M` only**) | 47 | `TX1` |
| Big word, score | `F.SG28` | 37 | `TX1` |
| Screen title | `F.SG24`, at (20, 38) | 32 | `TX1` |
| Card headline | `F.SG20` or `F.SG18` | 26 / 24 | `TX1` |
| Body, button label | `F.P16` | 22 | `TX1`, or `TX2` for secondary |
| Chip, caption, hint | `F.P13` | 18 | `TX2`; hints `TX3` |
| Eyebrow: the small spaced-out label | `F.P12`, UPPERCASE, track `26` | 17 | `TX2`, or `ACS` |
| Codes, addresses | `F.M12` | 17 | `TX2` or `ACS` |

- **`SG72` and `SG36` hold numbers only.** A letter in them is not drawn at all: `"Hello"` in `SG36` leaves the screen empty, and a `-` in `SG72` disappears. For a big word use `SG28`.
- One hero per screen. If two things are big, neither is.
- Lines of text must not touch. `y` is the top of a line and the line is as tall as the table says (`display.fline(font)`), so the next thing starts at least that far below. An `SG72` digit is about 43 wide: `88:88` is 193.
- Sentence case for titles and buttons ("Deep work", "Start"). UPPERCASE only for eyebrows.
- Join the parts of a hint with a middle dot: `'tap: start  \xb7  Back to leave'`.

### Layout

```
y 0    +----------------------------------------+
       | o EYEBROW                              |  header(): dot (24,15), eyebrow (36,9)
       | Title                         ( chip ) |  title (20,38), chip at the right
y 76   +----------------------------------------+
       |                                        |
       |     one hero, or a stack of cards      |  text from x 20, cards from x 16
       |                                        |
       +----------------------------------------+
       |           [  main button  ]            |  centre line H - 76, 48-52 tall
       |         hint line, P13, TX3            |  y = H - 38
y 368  +----------------------------------------+
```

- Positions and sizes are multiples of 4. Text sits 20 from the sides, cards 16, and cards are `W - 32` wide.
- Cards: radius 18, 16-18 of padding inside, 8-12 between them. A tile in a grid: radius 16.
- Touch targets are 48 or taller, and wide: the full row or half of it. A fingertip covers about 90px here, so no small buttons side by side.
- One primary (`kind=1`) button per screen. Other actions are quiet buttons or swipes.
- **Add the heights up before drawing.** The screen is wide and short: between the header (ends at y 76) and the main button (starts near H - 104) there are only about 180px. An `SG72` number takes 93 of them, a `ring()` of r 84 takes 168, three list rows of 56 take 168. A hero number and a big picture do not both fit: put an `SG36` number inside the ring, or drop the button and let a tap anywhere do its job. Use the width instead: two cards side by side, a number on the left and its picture on the right.
- **Nothing overlaps.** Text does not sit on the edge of a card, a number does not touch a button, and a `glow()` stays clear of cards and buttons. Leave 12 or more between blocks.
- Keep the four corners clear for 24px, and place the bottom rows from `H`, not from the top.
- A full-screen game has no header: an eyebrow and an `SG28` score top-left, lives top-right, and the rest is the game.

### Parts

| Part | Recipe |
|---|---|
| Stat card | `card(x, y, w, 96)`, eyebrow `P12` `TX2` at (x+16, y+14), value `SG28` at (x+16, y+38). Two fit side by side: each `(W - 40) // 2` wide |
| List row | `card()` 56 tall, label `P16` at x+18, value right-aligned in `TX2`. The selected row is filled `mix(BG, ACC, 40)` with `ACS` text |
| Chip | 26 tall, radius 13, `SF2`, `P13` `TX2` text 11 from each side. A status chip is `mix(BG, OK, 40)` with `OK` text |
| Toggle | pill 52 x 30, radius 15: `SF2` when off, `ACC` when on. Knob `dot(..., 11, TX1)` that glides across |
| Page dots | at y = H - 58: the current page a 14 x 5 `ACC` bar (radius 2), the others `dot(..., 2, TX3)` |
| Progress | `bar()` in a card, `ring()` round the hero |
| Nothing-here state | one `SG20` line in `TX1`, one `P13` line in `TX2` under it, centred. No icon needed |

### Motion

The screen redraws about 10 times a second. So:

- **Animate by the clock, never by counting frames:** `k = ease(time.ticks_diff(now, t0) / 400)` runs 0 to 1 over 400 ms at any frame rate.
- **Glide every value that changes** (a score, a bar, a ring, a position): each frame `shown += (target - shown) * 0.3`, and draw `shown`.
- **Arrive:** new content rises 16px while it fades in: draw at `y + int((1 - k) * 16)` in `mix(BG, col, int(k * 256))`. There is no opacity on this screen; fading on black is mixing the colour with `BG`.
- **Stagger** a list so its rows arrive 60 ms apart: `k = ease((ms - i * 60) / 300)`.
- **Press:** pass `down = hit(touch.pos(), ...)` to `button()` and it gives way under the finger.
- Small moves take 250-350 ms, a screen arriving 400-600 ms. Anything under 200 ms is a single frame, which is a jump.
- Celebrate results only (a goal reached, a level cleared): a burst of sparks and one chime.
- Never: blinking text, full-screen flashes, or more than two things moving at once on an app screen.

### Signature moves — give each app one or two

| Move | How |
|---|---|
| Hero in a ring | `ring()` of r 84 round an `SG36` number, with `glow()` inside it (see "Example: app screen") |
| Glow | `glow(x, y, r, ACC)` behind the hero or under a game piece. It is solid, so draw it first. One or two per screen, r up to 80 |
| Gradient | `display.rrect_grad(x, y, w, h, r, ACC, ACC2)`: the primary button, a paddle, a knob. Never the whole screen |
| Count-up | glide the number: `'%d' % int(shown + 0.5)` |
| Sparks | on a hit or a win, 8 dots fly out and fade (see `burst()` in "Example: game") |
| Shake | on a miss, offset everything drawn by a small random `(ox, oy)` that dies away in 5 frames |
| Tilt | let the picture lean with the device: with `sx` the smoothed `imu.accel()[0]`, `ox = int(sx * 14)` shifts a background layer one way and the foreground the other |

### Drawing budget

- **A still screen is drawn only when something changed** (see the Template). Games and running animations draw every frame. This is what makes the small battery last.
- Per frame: one `display.clear`, up to about 120 small shapes, at most 24 sparks, one or two glows.
- Costly: circles with r over 80, and `rrect_grad` or a translucent `rrect_a` over a large area. Never a full-screen `rrect_a` or `rrect_grad` every frame.
- A translucent fill over black looks the same as a solid fill in `mix(BG, col, alpha)` and costs far less: use `mix`. A translucent `rrect_a` circle also shows a faint line down its middle, so build halos with `glow()`.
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
| Space Grotesk, **numbers only** | `display.SG72` (digits and `:`), `display.SG36` (digits, space and `: . + - A P M`) | the hero number, a clock |
| Space Grotesk | `display.SG28` `SG24` `SG22` `SG20` `SG18` `SG12` | titles, headlines, scores |
| IBM Plex Sans | `display.P18` `P16` `P15` `P14` `P13` `P12` `P11` `P10` | body text, labels, hints |
| IBM Plex Mono | `display.M12` | codes, addresses |

- **`SG72` and `SG36` do not contain letters.** A character a font does not have is skipped there, so a word in `SG36` draws nothing. The biggest font for words is `SG28`.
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

All four swipes belong to the app. None of them closes it — the Back button does (see CRITICAL RULE 1). There is no long-press gesture: to detect a hold, time `touch.touching()` with `time.ticks_ms()`.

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

For drawing, the kit's `sin_d(degrees)` is shorter: it returns a float, and the cosine is `sin_d(d + 90)`. A float square root needs no module: `x ** 0.5`.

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
- A hit throws **sparks** in the colour of what was hit. A miss **shakes** the screen.
- The score **counts up**, and the thing to watch carries a `glow()`.
- Moving pieces leave a **tail**: two or three smaller, dimmer `dot()`s behind them, in `mix(BG, col, 70)`.
- Game over is a `card()` with the score as the hero, the best under it, and "tap to play again".
- Pieces are `dot()`s and rounded `display.rrect()`s in the accent and status colours, on black. No 5x7 text and no plain white rectangles.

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
| SCORE (eyebrow + SG28)     lives  | 64px HUD
+---------------------------------------+
|                                       |
|           GAME AREA                   | 304px
|           448 x 304                   |
|                                       |
+---------------------------------------+
```

Grid game (2048, Tetris):
```
+---------------- 448 ------------------+
|Score|   GRID AREA centered    | HI  |
|     |   (compute from H-HUD)  |     |
|     |                         |     |
+---------------------------------------+
```

App screen (lists, tools, readouts): see "Layout" in "The gotchiOS look". Text uses the typefaces, in the sizes under "Type"; nothing smaller than `P12`.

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
| Own colours, a second accent, a coloured background | The kit's neutrals and ONE accent, on black |
| Laying a screen out as if it were tall | Only about 180px sit between the header and the button — add the heights up |
| Redrawing a screen that has not changed | Draw only when something changed, or while something is moving |
| A value that jumps to its new place | Glide it: `shown += (target - shown) * 0.3` |
| Animating by counting frames | Use the clock: `ease(time.ticks_diff(now, t0) / 400)` |
| Shake or tilt as the only way to do something | Give it a tap that does the same |

## Template

The smallest app in the gotchiOS look: the kit's colours, a header, one hero, a hint. Start here and add the kit helpers the app needs.

```python
import display, touch, time, system, gc

W = display.WIDTH
H = display.HEIGHT
c = display.color
F = display

# Neutrals: the same in every app.
BG   = c(0, 0, 0)          # the screen. Pure black = pixels off
SF2  = c(29, 32, 40)       # chips, tracks, anything raised
TX1  = c(242, 244, 248)    # main text
TX2  = c(154, 161, 175)    # labels
TX3  = c(92, 99, 112)      # hints, disabled
# This app's ONE accent: four lines from the accent table.
ACC  = c(167, 139, 250)    # the accent
ACS  = c(196, 181, 253)    # its soft end, for text on a tint

def dot(x, y, r, col):                  # a smooth filled circle
    display.rrect(x - r, y - r, 2 * r, 2 * r, r, col)

def centred(y, s, font, col, trk=0):
    display.ftext((W - display.fwidth(s, font, trk)) // 2, y, s, font, col, trk)

def header(eyebrow, title, chip=None):  # the top of every screen
    dot(24, 15, 3, ACC)
    display.ftext(36, 9, eyebrow, F.P12, TX2, 26)
    display.ftext(20, 38, title, F.SG24, TX1)
    if chip:
        w = display.fwidth(chip, F.P13) + 22
        display.rrect(W - 20 - w, 40, w, 26, 13, SF2)
        display.ftext(W - 9 - w, 45, chip, F.P13, TX2)

count = 0
shown = -1

while True:
    g = touch.gesture()             # call it every frame: this is where Back closes the app
    if g == 'press':
        count += 1

    if count != shown:              # a still screen is drawn only when it changes
        shown = count
        display.clear(BG)
        header('HELLO', 'My app')
        centred(116, '%d' % count, F.SG72, TX1)
        centred(220, 'TAPS', F.P12, ACS, 26)
        centred(H - 38, 'tap anywhere  \xb7  Back to leave', F.P13, TX3)
        display.flush()
    time.sleep_ms(33)
```

## Example: app screen

A focus timer: the number in a ring with a glow, one primary button that gives under the finger, a ring that glides, and a screen that is drawn only while something moves or when something changed. Touch does everything; the Back button closes it.

```python
import display, touch, buzzer, time, system, gc

W = display.WIDTH
H = display.HEIGHT
c = display.color
F = display

# Neutrals: the same in every app.
BG   = c(0, 0, 0)          # the screen. Pure black = pixels off
SF2  = c(29, 32, 40)       # chips, tracks, anything raised
HAIR = c(42, 46, 56)       # 1px borders and dividers
TX1  = c(242, 244, 248)    # main text
TX2  = c(154, 161, 175)    # labels
TX3  = c(92, 99, 112)      # hints, disabled
OK   = c(52, 211, 153)     # status only
# This app's ONE accent: four lines from the accent table.
ACC  = c(251, 191, 36)     # amber: this app is about focus
ACC2 = c(217, 119, 6)
ONA  = BG

def mix(a, b, t):                       # blend two colours: t = 0 is a, 256 is b
    r = ((a >> 11) * (256 - t) + (b >> 11) * t) >> 8
    g = (((a >> 5) & 63) * (256 - t) + ((b >> 5) & 63) * t) >> 8
    bl = ((a & 31) * (256 - t) + (b & 31) * t) >> 8
    return (r << 11) | (g << 5) | bl

def ease(t):                            # 0..1 in, 0..1 out: quick start, soft landing
    t = 1.0 - min(1.0, max(0.0, t))
    return 1.0 - t * t * t

def dot(x, y, r, col):                  # a smooth filled circle
    display.rrect(x - r, y - r, 2 * r, 2 * r, r, col)

def glow(x, y, r, col):                 # soft halo on black. Draw it BEFORE what sits on it
    for i in range(4):
        dot(x, y, r - i * r // 5, mix(BG, col, 14 + i * 16))

def centred(y, s, font, col, trk=0):
    display.ftext((W - display.fwidth(s, font, trk)) // 2, y, s, font, col, trk)

def hit(p, x, y, w, h):                 # is the finger on this box (with 8px of grace)?
    return p and x - 8 <= p[0] < x + w + 8 and y - 8 <= p[1] < y + h + 8

def header(eyebrow, title, chip=None):  # the top of every screen
    dot(24, 15, 3, ACC)
    display.ftext(36, 9, eyebrow, F.P12, TX2, 26)
    display.ftext(20, 38, title, F.SG24, TX1)
    if chip:
        w = display.fwidth(chip, F.P13) + 22
        display.rrect(W - 20 - w, 40, w, 26, 13, SF2)
        display.ftext(W - 9 - w, 45, chip, F.P13, TX2)

def button(x, y, w, h, label, down, kind=0):    # kind: 0 quiet, 1 primary, 2 tinted
    if down:
        x += 2; y += 2; w -= 4; h -= 4
    r = min(18, h // 2)
    col = TX1
    if kind == 1:
        display.rrect_grad(x, y, w, h, r, ACC, ACC2)
        col = ONA
    elif kind == 2:
        display.rrect(x, y, w, h, r, mix(BG, ACC, 40))
        display.rrect_line(x, y, w, h, r, mix(BG, ACC, 90))
        col = ACS
    else:
        display.rrect(x, y, w, h, r, SF2 if down else SF1)
        display.rrect_line(x, y, w, h, r, HAIR)
    display.ftext(x + (w - display.fwidth(label, F.P16)) // 2,
                  y + (h - display.fline(F.P16)) // 2, label, F.P16, col)

def sin_d(d):                           # sine of an angle in degrees (there is no math module)
    d %= 360
    s = 1.0
    if d > 180:
        d -= 180
        s = -1.0
    p = d * (180 - d)
    return s * 4.0 * p / (40500 - p)

def ring(x, y, r, th, frac, col):       # progress ring, frac 0..1, from the top. Clears its inside
    dot(x, y, r, SF2)
    dot(x, y, r - th, BG)
    m = r - th // 2
    n = int(19 * m / th)
    for i in range(int(n * min(1.0, max(0.0, frac))) + 1):
        a = i * 360.0 / n
        dot(x + int(sin_d(a) * m), y - int(sin_d(a + 90) * m), th // 2, col)

FOCUS = 25 * 60
REST = 5 * 60
BX, BY, BW, BH = 60, H - 104, W - 120, 52       # the one button
CX, CY = W // 2, 168                            # the ring: 84 down to 252

resting = False
total = FOCUS
left = FOCUS
running = False
rounds = 0
tick = time.ticks_ms()
t0 = tick               # when this phase appeared, for the ring's entrance
shown = 0.0             # the ring as drawn: it glides towards the real value
last = None
fr = 0

def next_phase():
    global resting, total, left, running, rounds, t0, shown
    if not resting:
        rounds += 1
    resting = not resting
    total = REST if resting else FOCUS
    left = total
    running = False
    t0 = time.ticks_ms()
    shown = 0.0

def draw(down, k):
    col = OK if resting else ACC
    display.clear(BG)
    header('FOCUS', 'Break' if resting else 'Deep work', 'round %d' % (rounds + 1))
    ring(CX, CY, 84, 10, shown * k, col)
    glow(CX, CY, 58, col)
    centred(CY - 30, '%02d:%02d' % (left // 60, left % 60), F.SG36, TX1)
    centred(CY + 22, 'PAUSED' if not running else ('REST' if resting else 'FOCUS'), F.P12, TX2, 26)
    button(BX, BY, BW, BH, 'Pause' if running else 'Start', down, 1)
    centred(H - 38, 'swipe up: skip  \xb7  Back to leave', F.P13, TX3)
    display.flush()

while True:
    g = touch.gesture()
    p = touch.pos()
    now = time.ticks_ms()
    down = bool(hit(p, BX, BY, BW, BH))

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

    frac = 1.0 - left / total
    shown += (frac - shown) * 0.3       # glide, do not jump
    k = ease(time.ticks_diff(now, t0) / 600)
    moving = k < 1.0 or abs(frac - shown) > 0.002
    sig = (left, running, resting, down)
    if moving or sig != last:           # draw while something moves, or when something changed
        last = sig
        draw(down, k)

    fr += 1
    if fr % 120 == 0:
        gc.collect()
    time.sleep_ms(33)
```

## Example: game

Catch the falling stars. The paddle glides to the finger (or tilt steers it when no finger is down), a catch throws sparks, a miss shakes the screen, the score counts up, and the best score is kept.

```python
import display, touch, imu, audio, time, system, gc

W = display.WIDTH
H = display.HEIGHT
c = display.color
F = display

# Neutrals: the same in every app.
BG   = c(0, 0, 0)          # the screen. Pure black = pixels off
SF1  = c(20, 22, 28)       # cards
SF2  = c(29, 32, 40)       # chips, tracks, anything raised
HAIR = c(42, 46, 56)       # 1px borders and dividers
TX1  = c(242, 244, 248)    # main text
TX2  = c(154, 161, 175)    # labels
TX3  = c(92, 99, 112)      # hints, disabled
OK   = c(52, 211, 153)     # status only
WARN = c(251, 191, 36)
CRIT = c(248, 113, 113)
# This app's ONE accent: four lines from the accent table.
ACC  = c(56, 189, 248)     # sky
ACC2 = c(2, 132, 199)
ACS  = c(125, 211, 252)
ONA  = BG

def mix(a, b, t):                       # blend two colours: t = 0 is a, 256 is b
    r = ((a >> 11) * (256 - t) + (b >> 11) * t) >> 8
    g = (((a >> 5) & 63) * (256 - t) + ((b >> 5) & 63) * t) >> 8
    bl = ((a & 31) * (256 - t) + (b & 31) * t) >> 8
    return (r << 11) | (g << 5) | bl

def dot(x, y, r, col):                  # a smooth filled circle
    display.rrect(x - r, y - r, 2 * r, 2 * r, r, col)

def glow(x, y, r, col):                 # soft halo on black. Draw it BEFORE what sits on it
    for i in range(4):
        dot(x, y, r - i * r // 5, mix(BG, col, 14 + i * 16))

def centred(y, s, font, col, trk=0):
    display.ftext((W - display.fwidth(s, font, trk)) // 2, y, s, font, col, trk)

def card(x, y, w, h):
    display.rrect(x, y, w, h, 18, SF1)
    display.rrect_line(x, y, w, h, 18, HAIR)

def sin_d(d):                           # sine of an angle in degrees (there is no math module)
    d %= 360
    s = 1.0
    if d > 180:
        d -= 180
        s = -1.0
    p = d * (180 - d)
    return s * 4.0 * p / (40500 - p)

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

PY = H - 48             # the paddle's line
px = W / 2
sx = 0.0                # the tilt, smoothed
stars = []              # [x, y, speed]
parts = []              # sparks: [x, y, vx, vy, life, colour]
score = 0
shown = 0.0             # the score as drawn: it counts up
lives = 3
shake = 0
alive = True
fr = 0

def burst(x, y, col):
    for i in range(8):
        a = rand(360)
        v = 2 + rand(40) / 10.0
        parts.append([x, y, sin_d(a + 90) * v, sin_d(a) * v, 9, col])

while True:
    g = touch.gesture()
    p = touch.pos()

    if not alive:
        display.clear(BG)
        card(40, 76, W - 80, 200)
        centred(96, 'GAME OVER', F.P12, TX2, 26)
        centred(120, '%d' % score, F.SG72, TX1)
        centred(228, 'best %d' % best, F.P16, ACS)
        centred(H - 38, 'tap to play again  \xb7  Back to leave', F.P13, TX3)
        display.flush()
        if g == 'press':
            score = 0; shown = 0.0; lives = 3; stars = []; parts = []; alive = True
        time.sleep_ms(33)
        continue

    # --- update ---
    if p:
        px += (p[0] - px) * 0.5                 # follow the finger, smoothly
    else:
        sx += (imu.accel()[0] - sx) * 0.3       # no finger down: tilt steers
        px = max(50, min(W - 50, px + sx * 24))
    if fr % max(8, 26 - score // 4) == 0:
        stars.append([24 + rand(W - 48), 70.0, 3.5 + rand(30) / 10.0 + score * 0.05])
    for st in stars[:]:
        st[1] += st[2]
        if st[1] > PY - 12 and abs(st[0] - px) < 54:
            stars.remove(st)
            score += 1
            burst(st[0], PY - 8, ACC)
        elif st[1] > H:
            stars.remove(st)
            lives -= 1
            shake = 10
            if lives <= 0:
                alive = False
                if score > best:
                    best = score
                    system.writefile(BEST, '%d' % best)
                audio.tone(220, 180)            # once, on the result
    shown += (score - shown) * 0.3
    ox = oy = 0
    if shake:                                   # a miss shakes the whole screen
        ox = rand(shake * 2 + 1) - shake
        oy = rand(shake * 2 + 1) - shake
        shake -= 2

    # --- draw: everything is offset by (ox, oy) ---
    display.clear(BG)
    display.ftext(20 + ox, 12 + oy, 'SCORE', F.P12, TX2, 26)
    display.ftext(20 + ox, 30 + oy, '%d' % int(shown + 0.5), F.SG28, TX1)
    for i in range(3):
        dot(W - 28 - i * 20 + ox, 40 + oy, 6, ACC if i < lives else SF2)
    for st in stars:
        x = int(st[0]) + ox
        y = int(st[1]) + oy
        glow(x, y, 20, WARN)                    # each star carries its own light
        dot(x, y - 22, 3, mix(BG, WARN, 70))    # and a fading tail
        dot(x, y - 13, 5, mix(BG, WARN, 140))
        dot(x, y, 8, WARN)
    for q in parts:
        q[0] += q[2]; q[1] += q[3]; q[3] += 0.4; q[4] -= 1
        dot(int(q[0]) + ox, int(q[1]) + oy, 2 + q[4] // 4, mix(BG, q[5], q[4] * 28))
    parts = [q for q in parts if q[4] > 0][-24:]
    display.rrect_grad(int(px) - 50 + ox, PY + oy, 100, 16, 8, ACS, ACC2)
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

# Neutrals: the same in every app.
BG   = c(0, 0, 0)          # the screen. Pure black = pixels off
SF1  = c(20, 22, 28)       # cards
SF2  = c(29, 32, 40)       # chips, tracks, anything raised
HAIR = c(42, 46, 56)       # 1px borders and dividers
TX1  = c(242, 244, 248)    # main text
TX2  = c(154, 161, 175)    # labels
TX3  = c(92, 99, 112)      # hints, disabled
OK   = c(52, 211, 153)     # status only
WARN = c(251, 191, 36)
CRIT = c(248, 113, 113)
# This app's ONE accent: four lines from the accent table.
ACC  = c(167, 139, 250)    # the accent
ACC2 = c(124, 58, 237)     # its deep end, for gradients
ACS  = c(196, 181, 253)    # its soft end, for text on a tint
ONA  = TX1                 # text on an accent fill

def dot(x, y, r, col):                  # a smooth filled circle
    display.rrect(x - r, y - r, 2 * r, 2 * r, r, col)

def centred(y, s, font, col, trk=0):
    display.ftext((W - display.fwidth(s, font, trk)) // 2, y, s, font, col, trk)

def header(eyebrow, title, chip=None):  # the top of every screen
    dot(24, 15, 3, ACC)
    display.ftext(36, 9, eyebrow, F.P12, TX2, 26)
    display.ftext(20, 38, title, F.SG24, TX1)
    if chip:
        w = display.fwidth(chip, F.P13) + 22
        display.rrect(W - 20 - w, 40, w, 26, 13, SF2)
        display.ftext(W - 9 - w, 45, chip, F.P13, TX2)

def card(x, y, w, h):
    display.rrect(x, y, w, h, 18, SF1)
    display.rrect_line(x, y, w, h, 18, HAIR)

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
            display.clear(BG)
            header('SERVER', 'Web server', 'online' if ip else 'no WiFi')
            card(16, 84, W - 32, 128)
            display.ftext(34, 98, 'OPEN IN A BROWSER', F.P12, TX2, 26)
            if ip:
                display.ftext(34, 122, 'http://%s:%d/' % (ip, PORT), F.SG20, ACS)
            else:
                display.ftext(34, 122, 'Waiting for WiFi', F.SG20, WARN)
            display.ftext(34, 160, 'GET  /            a page', F.M12, TX2)
            display.ftext(34, 180, 'GET  /api/info    JSON', F.M12, TX2)
            centred(226, '%d' % hits, F.SG36, TX1)
            centred(280, 'REQUESTS SERVED', F.P12, TX2, 26)
            centred(H - 38, 'Back to stop the server', F.P13, TX3)
            display.flush()
        time.sleep_ms(100)
        gc.collect()
finally:
    http.server.stop()          # runs however the app ends
```
