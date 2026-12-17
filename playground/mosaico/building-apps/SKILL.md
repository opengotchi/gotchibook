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

8. **Colors:** Always `display.color(r, g, b)`, never hardcode RGB565. AMOLED blacks are true black — `display.color(0,0,0)` costs no power, so dark UIs are cheap.

9. **Never hardcode 480.** Derive from `display.WIDTH` / `display.HEIGHT` so the app also runs on other gotchiOS panels.

10. **Touch is the control; motion is a second one.** Menus, buttons and every choice the user makes work by touch: taps, drags and swipes. The motion sensor (`imu`) may steer a game by tilt or answer a shake; an app that uses it says so on screen, and gives a shake a tap that does the same. Button 2 is the Back button: never read it with `buttons.pressed(2)` and never give it another job. Button 1 (AI) may be offered only as an extra shortcut for something touch already does, never as the only way to play, navigate or confirm.

11. **No clock chip.** Check `rtc.status() == 'synced'` before `rtc.now()`, and draw a "syncing" state until then. `rtc.now()` raises `OSError` before the first sync.

12. **Never use a bare `try: ... except:` in the main loop, and never catch `SystemExit`.** The OS closes an app by raising `SystemExit` — inside `touch.gesture()`, or inside the next `time.sleep_ms()` / `display.flush()` if the app is not reading gestures. A bare `except:` swallows it and the app cannot be closed. Catch `Exception` instead.

13. **Camera and body are optional hardware.** Always check `camera.available()` / `body.available()` and draw a "not connected" state when it is `False`.

14. **Keep files under 15KB.** Larger works but loads from slower PSRAM.

15. **Follow the gotchiOS look.** Every app starts from the kit in the next section and uses its colours, typefaces and layout. No other palette, no 5x7 `display.text` for interface text, no jagged `display.circle_filled` where `dot()` belongs.

## The gotchiOS look — every app wears it

gotchiOS has one visual language: the one its home screen and built-in apps use. An app that follows it looks like part of the device. It comes down to five ideas:

1. **Black first.** The screen is pure black (`BG`); on this AMOLED black pixels are switched off. Content is light on black, and cards are only a little lighter than black. Never fill the screen with a bright or coloured background.
2. **One accent.** An app has ONE accent colour and spends it on the one thing that matters on each screen: the ring round the main number, the primary button, the selected item. Everything else is the neutrals. `OK` / `WARN` / `CRIT` are for status, not decoration.
3. **Type carries the screen.** One hero per screen (a big number or a short title), then quiet labels. Always the typefaces (`display.ftext`), never the 5x7 pixel font.
4. **Round and smooth.** Cards, buttons, bars and circles are drawn with `display.rrect*`, which is anti-aliased. `display.circle_filled`, `display.circle` and `display.line` have jagged edges: draw circles with `dot()` from the kit, and keep `rect_filled` for 1px rules.
5. **It moves.** A value glides to its new place, a pressed button gives way, things arrive with an ease. Nothing blinks and nothing jumps.

### The kit — the top of every app

Start every app with this block. The neutrals stay exactly as they are. Set the four accent lines from the accent table. Delete the helpers and colours the app does not use (files must stay under 15KB), and do not rename what is left.

```python
import display, touch, time, system, gc, math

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

def ring(x, y, r, th, frac, col):       # progress ring, frac 0..1, from the top. Clears its inside
    dot(x, y, r, SF2)
    dot(x, y, r - th, BG)
    m = r - th // 2
    n = int(19 * m / th)
    for i in range(int(n * min(1.0, max(0.0, frac))) + 1):
        a = i * 6.2832 / n - 1.5708
        dot(x + int(math.cos(a) * m), y + int(math.sin(a) * m), th // 2, col)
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
y 0    +------------------------------------------+
       | o EYEBROW                                |  header(): dot (24,15), eyebrow (36,9)
       | Title                           ( chip ) |  title (20,38), chip at the right
y 76   +------------------------------------------+
       |                                          |
       |      one hero, or a stack of cards       |  text from x 20, cards from x 16
       |                                          |
       +------------------------------------------+
       |            [  main button  ]             |  centre line H - 76, 48-56 tall
       |          hint line, P13, TX3             |  y = H - 38
y 480  +------------------------------------------+
```

- Positions and sizes are multiples of 4. Text sits 20 from the sides, cards 16, and cards are `W - 32` wide.
- Cards: radius 18, 16-18 of padding inside, 8-12 between them. A tile in a grid: radius 16.
- Touch targets are 48 or taller, and wide: the full row or half of it. A fingertip covers about 90px here, so no small buttons side by side.
- One primary (`kind=1`) button per screen. Other actions are quiet buttons or swipes.
- **Add the heights up before drawing.** Between the header (ends at y 76) and the main button (starts near H - 104) there are about 290px. An `SG72` number takes 93 of them, a `ring()` of r 124 takes 248, a row of two dice 150. A hero number and a big picture do not both fit: make the number `SG36`, or drop the button and let a tap anywhere do its job.
- **Nothing overlaps.** Text does not sit on the edge of a card, a number does not touch a button, and a `glow()` stays clear of cards and buttons. Leave 12 or more between blocks.
- Keep the four corners clear for 24px, and place the bottom rows from `H`, not from the top.
- A full-screen game has no header: an eyebrow and an `SG28` score top-left, lives top-right, and the rest is the game.

### Parts

| Part | Recipe |
|---|---|
| Stat card | `card(x, y, w, 96)`, eyebrow `P12` `TX2` at (x+16, y+14), value `SG28` at (x+16, y+38) |
| List row | `card()` 56 tall, label `P16` at x+18, value right-aligned in `TX2`. The selected row is filled `mix(BG, ACC, 40)` with `ACS` text |
| Chip | 26 tall, radius 13, `SF2`, `P13` `TX2` text 11 from each side. A status chip is `mix(BG, OK, 40)` with `OK` text |
| Toggle | pill 52 x 30, radius 15: `SF2` when off, `ACC` when on. Knob `dot(..., 11, TX1)` that glides across |
| Page dots | at y = H - 58: the current page a 14 x 5 `ACC` bar (radius 2), the others `dot(..., 2, TX3)` |
| Progress | `bar()` in a card, `ring()` round the hero |
| Nothing-here state | one `SG20` line in `TX1`, one `P13` line in `TX2` under it, centred. No icon needed |

### Motion

The screen redraws about 12-15 times a second at best: sending one frame to the panel takes about 25 ms on its own. So:

- **Animate by the clock, never by counting frames:** `k = ease(time.ticks_diff(now, t0) / 400)` runs 0 to 1 over 400 ms at any frame rate.
- **Glide every value that changes** (a score, a bar, a ring, a position): each frame `shown += (target - shown) * 0.3`, and draw `shown`.
- **Arrive:** new content rises 16px while it fades in: draw at `y + int((1 - k) * 16)` in `mix(BG, col, int(k * 256))`. There is no opacity on this screen; fading on black is mixing the colour with `BG`.
- **Stagger** a list so its rows arrive 60 ms apart: `k = ease((ms - i * 60) / 300)`.
- **Press:** pass `down = hit(touch.pos(), ...)` to `button()` and it gives way under the finger.
- Small moves take 200-300 ms, a screen arriving 400-600 ms. Anything under 150 ms is a single frame, which is a jump.
- Celebrate results only (a goal reached, a level cleared): a burst of sparks and one chime.
- Never: blinking text, full-screen flashes, or more than two things moving at once on an app screen.

### Signature moves — give each app one or two

| Move | How |
|---|---|
| Hero in a ring | `ring()` round an `SG72` number, with `glow()` inside it (see "Example: app screen") |
| Glow | `glow(x, y, r, ACC)` behind the hero or under a game piece. It is solid, so draw it first. One or two per screen, r up to 100 |
| Gradient | `display.rrect_grad(x, y, w, h, r, ACC, ACC2)`: the primary button, a paddle, a knob. Never the whole screen |
| Count-up | glide the number: `'%d' % int(shown + 0.5)` |
| Sparks | on a hit or a win, 8 dots fly out and fade (see `burst()` in "Example: game") |
| Shake | on a miss, offset everything drawn by a small random `(ox, oy)` that dies away in 5 frames |
| Tilt | let the picture lean with the device: `ox = int(sx * 14)` shifts a background layer one way and the foreground the other (see `imu`) |

### Drawing budget

- **A still screen is drawn only when something changed** (see the Template). Games and running animations draw every frame. This is what makes the small battery last.
- Per frame: one `display.clear`, up to about 150 small shapes, at most 24 sparks, one or two glows.
- Costly: circles with r over 100, and `rrect_grad` or a translucent `rrect_a` over a large area. Never a full-screen `rrect_a` or `rrect_grad` every frame.
- A translucent fill over black looks the same as a solid fill in `mix(BG, col, alpha)` and costs far less: use `mix`. A translucent `rrect_a` circle also shows a faint line down its middle, so build halos with `glow()`.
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
| Space Grotesk, **numbers only** | `display.SG72` (digits and `:`), `display.SG36` (digits, space and `: . + - A P M`) | the hero number, a clock |
| Space Grotesk | `display.SG28` `SG24` `SG22` `SG20` `SG18` `SG12` | titles, headlines, scores |
| IBM Plex Sans | `display.P18` `P16` `P15` `P14` `P13` `P12` `P11` `P10` | body text, labels, hints |
| IBM Plex Mono | `display.M12` | codes, addresses |

- **`SG72` and `SG36` do not contain letters.** A character a font does not have is skipped there, so a word in `SG36` draws nothing. The biggest font for words is `SG28`.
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
| Fires, jumps, flaps, picks a card | Tap — `'press'` |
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
- A hit throws **sparks** in the colour of what was hit. A miss **shakes** the screen.
- The score **counts up**, and the thing to watch carries a `glow()`.
- Moving pieces leave a **tail**: two or three smaller, dimmer `dot()`s behind them, in `mix(BG, col, 70)`.
- Game over is a `card()` with the score as the hero, the best under it, and "tap to play again".
- Pieces are `dot()`s and rounded `display.rrect()`s in the accent and status colours, on black. No 5x7 text and no plain white rectangles.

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
| SCORE (eyebrow + SG28)      lives  | 64px HUD
+----------------------------------------+
|                                        |
|            GAME AREA                   | 416px
|            480 x 416                   |
|                                        |
+----------------------------------------+
```

Grid game (2048, Tetris) — the screen is square, so put the HUD above the grid, not beside it:
```
+----------------- 480 ------------------+
| Score                           Best   | 48px HUD
+----------------------------------------+
|          GRID AREA, centred            |
|      (square, side = H - HUD - pad)    |
|                                        |
+----------------------------------------+
```

App screen (lists, tools, readouts): see "Layout" in "The gotchiOS look".

Layout rules:
- The top band (title, status) stays at the top; the bottom band (buttons, hints, page dots) is placed from `H`, not from the top.
- Widths follow the screen: cards span `W - 2 * margin`, grids fit as many columns as they can.
- A composition that sits mid-screen (a face, an empty-state message) stays together and is centred.
- Keep a 16-20px margin from every edge. Make touch targets 48px or taller.
- Text uses the typefaces, in the sizes under "Type". Nothing smaller than `P12`.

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
| Own colours, a second accent, a coloured background | The kit's neutrals and ONE accent, on black |
| Redrawing a screen that has not changed | Draw only when something changed, or while something is moving |
| A value that jumps to its new place | Glide it: `shown += (target - shown) * 0.3` |
| Animating by counting frames | Use the clock: `ease(time.ticks_diff(now, t0) / 400)` |
| Steering with `imu.tilt()[1]` | It runs backwards (positive = left edge lower). Steer with `imu.accel()[0]` |
| Shake or tilt as the only way to do something | Give it a tap that does the same |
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
        centred(170, '%d' % count, F.SG72, TX1)
        centred(262, 'TAPS', F.P12, ACS, 26)
        centred(H - 38, 'tap anywhere  \xb7  Back to leave', F.P13, TX3)
        display.flush()
    time.sleep_ms(33)
```

## Example: app screen

A focus timer: the hero number in a ring with a glow, one primary button that gives under the finger, a ring that glides, and a screen that is drawn only while something moves or when something changed. Button 1 is a shortcut for the button.

```python
import display, touch, buttons, audio, time, system, gc, math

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

def ring(x, y, r, th, frac, col):       # progress ring, frac 0..1, from the top. Clears its inside
    dot(x, y, r, SF2)
    dot(x, y, r - th, BG)
    m = r - th // 2
    n = int(19 * m / th)
    for i in range(int(n * min(1.0, max(0.0, frac))) + 1):
        a = i * 6.2832 / n - 1.5708
        dot(x + int(math.cos(a) * m), y + int(math.sin(a) * m), th // 2, col)

FOCUS = 25 * 60
REST = 5 * 60
BX, BY, BW, BH = 60, H - 104, W - 120, 52       # the one button
CX, CY = W // 2, 218

resting = False
total = FOCUS
left = FOCUS
running = False
rounds = 0
tick = time.ticks_ms()
t0 = tick               # when this phase appeared, for the ring's entrance
shown = 0.0             # the ring as drawn: it glides towards the real value
last = None
prev1 = False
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
    ring(CX, CY, 124, 12, shown * k, col)
    glow(CX, CY, 92, col)
    centred(CY - 46, '%02d:%02d' % (left // 60, left % 60), F.SG72, TX1)
    centred(CY + 38, 'PAUSED' if not running else ('REST' if resting else 'FOCUS'), F.P12, TX2, 26)
    button(BX, BY, BW, BH, 'Pause' if running else 'Start', down, 1)
    centred(H - 38, 'swipe up: skip  \xb7  Back to leave', F.P13, TX3)
    display.flush()

while True:
    g = touch.gesture()
    p = touch.pos()
    now = time.ticks_ms()
    down = bool(hit(p, BX, BY, BW, BH))

    b1 = buttons.pressed(1)             # shortcut: Button 1 does what the button does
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

Catch the falling stars. The paddle glides to the finger, a catch throws sparks, a miss shakes the screen, the score counts up, and the best score is kept.

```python
import display, touch, audio, time, system, gc, math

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

PY = H - 56             # the paddle's line
px = W / 2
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
        a = rand(628) / 100.0
        v = 2 + rand(40) / 10.0
        parts.append([x, y, math.cos(a) * v, math.sin(a) * v, 9, col])

while True:
    g = touch.gesture()
    p = touch.pos()

    if not alive:
        display.clear(BG)
        card(40, 130, W - 80, 220)
        centred(156, 'GAME OVER', F.P12, TX2, 26)
        centred(184, '%d' % score, F.SG72, TX1)
        centred(290, 'best %d' % best, F.P16, ACS)
        centred(H - 38, 'tap to play again  \xb7  Back to leave', F.P13, TX3)
        display.flush()
        if g == 'press':
            score = 0; shown = 0.0; lives = 3; stars = []; parts = []; alive = True
        time.sleep_ms(33)
        continue

    # --- update ---
    if p:
        px += (p[0] - px) * 0.5                 # follow the finger, smoothly
    if fr % max(8, 26 - score // 4) == 0:
        stars.append([24 + rand(W - 48), 70.0, 4.0 + rand(30) / 10.0 + score * 0.05])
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

## Example: tilt

A spirit level: the bubble floats to the high side as the device is tilted.

```python
import display, touch, imu, time, system, gc, math

W = display.WIDTH
H = display.HEIGHT
c = display.color
F = display

# Neutrals: the same in every app.
BG   = c(0, 0, 0)          # the screen. Pure black = pixels off
HAIR = c(42, 46, 56)       # 1px borders and dividers
TX1  = c(242, 244, 248)    # main text
TX2  = c(154, 161, 175)    # labels
TX3  = c(92, 99, 112)      # hints, disabled
WARN = c(251, 191, 36)
# This app's ONE accent: four lines from the accent table.
ACC  = c(52, 211, 153)     # mint
ACS  = c(110, 231, 183)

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

CX, CY, R = W // 2, 232, 150
sx = sy = 0.0
fr = 0

while True:
    touch.gesture()
    ax, ay, az = imu.accel()
    sx += (ax - sx) * 0.25              # smooth the sensor, or the bubble shivers
    sy += (ay - sy) * 0.25
    deg = math.sqrt(sx * sx + sy * sy) * 57.3
    flat = deg < 1.5
    col = ACC if flat else WARN
    # ax grows as the right edge drops, ay as the bottom edge drops: a bubble
    # floats the other way, towards the high side.
    bx = CX - int(max(-1.0, min(1.0, sx * 2.5)) * (R - 34))
    by = CY - int(max(-1.0, min(1.0, sy * 2.5)) * (R - 34))

    display.clear(BG)
    dot(24, 15, 3, col)
    display.ftext(36, 9, 'LEVEL', F.P12, TX2, 26)
    dot(CX, CY, R, HAIR)
    dot(CX, CY, R - 2, BG)
    glow(bx, by, 58, col)
    display.rect_filled(CX - 44, CY, 88, 1, HAIR)
    display.rect_filled(CX, CY - 44, 1, 88, HAIR)
    dot(bx, by, 30, col)
    dot(bx - 9, by - 10, 7, mix(col, TX1, 150))
    s = '%.1f' % deg
    w = display.fwidth(s, F.SG36)
    display.ftext((W - w) // 2 - 6, H - 80, s, F.SG36, TX1)
    display.ftext((W + w) // 2 - 2, H - 78, '\xb0', F.SG20, TX2)
    centred(H - 34, 'LEVEL' if flat else 'TILT TO CENTRE', F.P12, ACS if flat else TX3, 26)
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

BG  = c(0, 0, 0)
FG  = c(242, 244, 248)
DIM = c(154, 161, 175)
OK  = c(52, 211, 153)

BOX_X = 16
BOX_Y = 64
BOX_W = W - 32
BOX_H = H - BOX_Y - 80

def centred(y, text, font, col):
    display.ftext((W - display.fwidth(text, font)) // 2, y, text, font, col)

live = False
misses = 0
next_look = 0
shots = 0
note = ''
prev = False
fr = 0

while True:
    now = time.ticks_ms()
    g = touch.gesture()         # Back closes the app; the OS turns the camera off

    cur = buttons.pressed(1)
    shoot = (cur and not prev) or g == 'press'
    prev = cur

    # No camera yet: look for one a few times a second.
    if not live and time.ticks_diff(now, next_look) >= 0:
        next_look = now + 700
        if camera.available():
            live = camera.start()
            misses = 0

    display.clear(BG)
    display.ftext(20, 20, "Camera", display.SG24, FG)
    if live:
        if camera.show(BOX_X, BOX_Y, BOX_W, BOX_H):
            misses = 0
            if shoot:
                shots += 1
                size = camera.snap('/littlefs/photos/img_%04d.jpg' % shots)
                note = "Saved" if size else "Could not save"
        else:
            misses += 1
            if misses >= 3:             # pulled out, most likely
                camera.stop()
                live = False
        centred(H - 56, "tap: shoot    Back: exit", display.P16, DIM)
    else:
        centred(H // 2 - 20, "No camera", display.SG24, FG)
        centred(H // 2 + 20, camera.status(), display.P16, DIM)
    if note:
        display.ftext(W - 20 - display.fwidth(note, display.P16), 26, note, display.P16, OK)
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
            display.clear(BG)
            header('SERVER', 'Web server', 'online' if ip else 'no WiFi')
            card(16, 84, W - 32, 150)
            display.ftext(34, 100, 'OPEN IN A BROWSER', F.P12, TX2, 26)
            if ip:
                display.ftext(34, 126, 'http://%s:%d/' % (ip, PORT), F.SG20, ACS)
            else:
                display.ftext(34, 126, 'Waiting for WiFi', F.SG20, WARN)
            display.ftext(34, 170, 'GET  /            a page', F.M12, TX2)
            display.ftext(34, 192, 'GET  /api/info    JSON', F.M12, TX2)
            centred(268, '%d' % hits, F.SG72, TX1)
            centred(360, 'REQUESTS SERVED', F.P12, TX2, 26)
            centred(H - 38, 'Back to stop the server', F.P13, TX3)
            display.flush()
        time.sleep_ms(100)
        gc.collect()
finally:
    http.server.stop()          # runs however the app ends
```
