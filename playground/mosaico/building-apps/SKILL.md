---
name: gotchi
description: "Write MicroPython apps for a gotchiOS device (mosaico). Use when user mentions gotchi, mosaico, creating, or building an app."
metadata:
  openclaw:
    emoji: "🐾"
---

# gotchiOS — Building Apps (OpenGotchi mosaico)

Write MicroPython apps for a mosaico (Espressif ESP-Mosaico — ESP32-S31, CO5300 QSPI AMOLED **480x480** square, capacitive touch, 2 buttons, ES8311 speaker + mic, battery gauge, WiFi, 16MB flash + PSRAM, plus an optional plug-in camera and an optional robot body).

## Behavior rules

- Focus purely on writing correct app code. The playground handles running and installing the app itself — never ask the user for a device hash, secret, or any connection detail.
- Always include `app_logo_raw` — 1bpp 24x24 pixel icon as base64 (72 bytes raw). Generate one if the user doesn't provide it.
- File naming: `breakout.py` → "breakout", `space_invaders.py` → "space invaders". Prefix `z_` to sort to end.

## Device spec

| | mosaico |
|---|---|
| Display | CO5300 QSPI AMOLED, **480 x 480** square, used in its native orientation |
| Touch | CST9220 capacitive (I2C 0x5A) |
| Buttons | **Button 1** (AI) and **Button 2** (BOOT). Buttons 3-4 are NOT wired. The POWER button belongs to the system |
| Buzzer | No piezo — `buzzer.tone()` is a soft chime on the speaker; `buzzer.click()` / `buzzer.beep()` are silent |
| Audio | ES8311 codec: speaker + microphone, 16-bit mono PCM |
| IMU | **None.** `imu.*` still imports but always returns zeros |
| RTC | **No clock chip.** The time comes from the internet once WiFi is up |
| Power | BQ27220 fuel gauge — battery voltage, percent, charging state. The cell is tiny (65 mAh) |
| Camera | Optional plug-in camera module → `camera` |
| Body | Optional StackChan robot body (head motors, lights, touch pads) → `body` |
| Network | WiFi + MQTT + HTTP client + on-device HTTP server |

## Writing apps — CRITICAL RULES

1. **Exit gesture REQUIRED in every app main loop. The exit gesture is `swipe_left`.**

   ```python
   g = touch.gesture()
   if g == 'swipe_left':      # ✅ CORRECT — 'swipe_left' is the exit gesture
       system.exit()
   ```

   **Never build anything on `swipe_right`.** The OS itself closes the app on a right swipe: `touch.gesture()` never returns `'swipe_right'` to an app, so code that waits for it (back, previous page, undo) never runs.

   ```python
   # ❌ WRONG — this branch is never reached. The app is already closed.
   if g == 'swipe_right':
       page -= 1
   ```

   Use `swipe_up` / `swipe_down` or a tap on an on-screen button for in-app navigation.

   **The one exception is a game played by swiping in all four directions** (2048, snake, sliding puzzle, maze). There `swipe_left` and `swipe_right` are moves, so neither may close the game. Such a game follows "Swipe games" under "Game patterns" instead: it reads gestures through the `gesture()` wrapper shown there and exits on an on-screen ✕ button.

2. **Sleep REQUIRED in every loop:** `time.sleep_ms(33)` minimum. A loop that never sleeps starves the rest of the OS and empties the small battery.

3. **Call `gc.collect()` periodically** in long-running apps.

4. **DO NOT USE:** `str()`, f-strings, `.format()`, `print()`, `open()`, `with`, decorators, `async` / `await`, `yield`. Apps that use them are rejected.

5. **Use `%` formatting:** `"%d" % n` not `str(n)`. `"%s %d" % (a, b)` not f-strings.

6. **Imports go at the top of the file, and only the modules in this document exist.** `math` is available. `random` and `json` are NOT — use the workarounds below.

7. **Display:** 480x480, call `display.flush()` once per frame, `display.clear(color)` before redraw. `display.text(x, y, string, size, color)` — x,y first!

8. **Colors:** Always `display.color(r, g, b)`, never hardcode RGB565. AMOLED blacks are true black — `display.color(0,0,0)` costs no power, so dark UIs are cheap.

9. **Never hardcode 480.** Derive from `display.WIDTH` / `display.HEIGHT` so the app also runs on other gotchiOS panels.

10. **Touch is the control. Buttons are only a shortcut, and there is no IMU.** Every app must be fully usable with touch alone — taps, drags and swipes. Buttons 1 and 2 are two small side buttons (AI and BOOT): offer one only as an extra shortcut for something touch already does, never as the only way to play, navigate or confirm, and never as a game's main control. Never use tilt or shake as a control — `imu.accel()` is always `(0.0, 0.0, 0.0)` here.

11. **No clock chip.** Check `rtc.status() == 'synced'` before `rtc.now()`, and draw a "syncing" state until then. `rtc.now()` raises `OSError` before the first sync.

12. **Never put `touch.gesture()` or `system.exit()` inside a bare `try: ... except:`.** Leaving an app is delivered as a `SystemExit` exception, and a bare `except:` swallows it — the app can then never be closed. Catch `Exception` instead. The only place an app may catch `SystemExit` is the small `gesture()` wrapper shown in "Swipe games" and "Cleaning up on exit".

13. **Camera and body are optional hardware.** Always check `camera.available()` / `body.available()` and draw a "not connected" state when it is `False`.

14. **Keep files under 15KB.** Larger works but loads from slower PSRAM.

## Quick API

```python
import display, touch, time, system, gc, buttons, buzzer, battery, rtc, math
import audio, http, wifi, mqtt
import camera, body                      # mosaico only, optional hardware

# Display
display.color(r,g,b)  display.clear(c)  display.text(x,y,s,sz,c)
display.rect_filled(x,y,w,h,c)  display.circle_filled(cx,cy,r,c)
display.line(x0,y0,x1,y1,c)  display.flush()
display.rrect(x,y,w,h,r,c)  display.ftext(x,y,s,font,c)  display.jpeg(path,x,y,w,h)

# Input
touch.gesture()  touch.pos()  touch.touching()
buttons.pressed(1)  buttons.pressed(2)  buttons.any()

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

Font: built-in 5x7 monospace. Char advance is `6 * (size + 1)` px and glyph height is `7 * (size + 1)` px — size 0 = 6px wide, 1 = 12px, 2 = 18px, 3 = 24px per char. Only ASCII 32-126 is drawn.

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
| Space Grotesk | `display.SG72` `SG36` `SG28` `SG24` `SG22` `SG20` `SG18` `SG12` | titles, big numbers |
| IBM Plex Sans | `display.P18` `P16` `P15` `P14` `P13` `P12` `P11` `P10` | body text, labels, hints |
| IBM Plex Mono | `display.M12` | codes, addresses |

A circle is a rounded square: `display.rrect(cx - r, cy - r, 2 * r, 2 * r, r, color)`.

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

Gestures an app receives: `"none"`, `"press"`, `"release"`, `"swipe_up"`, `"swipe_down"`, `"swipe_left"`.

- `"swipe_left"` is the app **exit** gesture (see CRITICAL RULE 1).
- `"swipe_right"` never reaches an app — the OS closes the app on it.
- A four-direction swipe game is the exception to both: it takes `swipe_left` and `swipe_right` as moves (see "Swipe games").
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
buttons.pressed(n)    # n=1-4, returns bool
buttons.any()         # any button pressed?
buttons.which()       # list of pressed button numbers
buttons.count(n)      # total presses of button n so far — never misses a short tap
```

**Button 1 is the AI button, Button 2 is the BOOT button.** `buttons.pressed(3)` and `buttons.pressed(4)` always return `False`. A number outside 1-4 raises `ValueError`.

Buttons are a shortcut, not a control scheme (CRITICAL RULE 10). Wire one to an action only when a tap, drag or swipe already does the same thing, and do not build a game around them.

Edge detection pattern:
```python
prev = [False, False]
while True:
    for i in (1, 2):
        cur = buttons.pressed(i)
        if cur and not prev[i - 1]:
            pass  # button i just pressed
        prev[i - 1] = cur
    time.sleep_ms(33)
```

### imu — not available

There is no motion sensor on this device in gotchiOS. `import imu` works so that apps written for other gotchis still load, but `imu.accel()`, `imu.gyro()`, `imu.tilt()` and `imu.temperature()` always return zeros. Do not offer tilt or shake controls — use touch.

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

Handlers run on the MicroPython task, one request at a time, and block the app while running — keep them short. **Always `http.server.stop()` before the app closes** — including when the OS closes it on a right swipe (see "Cleaning up on exit").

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
- The OS turns the camera off when the app closes, but call `camera.stop()` yourself on exit anyway.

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
- **On exit: `body.light(0, 0, 0)` then `body.sleep()`.**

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

The OS closes the app on a right swipe by raising `SystemExit` inside `touch.gesture()`, so code after your `swipe_left` check does not run in that case. An app that leaves something running — the HTTP server, the recorder, the body's motors or lights — must read gestures through a wrapper so the clean-up runs on both ways out:

```python
def cleanup():
    http.server.stop()

def gesture():
    try:
        return touch.gesture()
    except SystemExit:        # the OS is closing the app
        cleanup()
        system.exit()

while True:
    g = gesture()
    if g == 'swipe_left':
        cleanup()
        system.exit()
    # ... draw ...
    time.sleep_ms(33)
```

Apps that only draw and read input do not need this.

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
| Moves one step in a direction (2048, snake, sliding puzzle, maze) | Swipes in all four directions — see "Swipe games" |
| Holds to charge or accelerate | Time `touch.touching()` |

There is no tilt on this device — steer with the finger:
```python
p = touch.pos()
if p:
    player_x = p[0]                    # follow the finger
    # or: player_x += 6 if p[0] > W // 2 else -6   # left half / right half
```

### Swipe games

A game whose moves ARE swipes needs all four directions. Written the normal way it is unplayable: the first left swipe hits the `swipe_left` exit and the first right swipe makes the OS close the app. In a swipe game, and only in a swipe game, do all three of these:

1. **Read gestures through the wrapper below.** The OS delivers its right-swipe close as a `SystemExit` raised inside `touch.gesture()`. Catching it there — and nowhere else — turns the right swipe back into a move.
2. **Do not exit on `swipe_left`.** It is a move.
3. **Draw a ✕ close button in the top-right corner on every screen** — title, play, pause and game over. It is now the only way out, so draw it last so nothing covers it, and keep the playfield out of that corner.

```python
XS = 56                          # ✕ button size
XX = W - XS - 12                 # top-right corner
XY = 12

def gesture():
    try:
        return touch.gesture()
    except SystemExit:           # the OS's right-swipe close — a move in this game
        return 'swipe_right'

def draw_close():
    display.rrect(XX, XY, XS, XS, 14, GRAY)
    display.line(XX + 19, XY + 19, XX + XS - 19, XY + XS - 19, WHITE)
    display.line(XX + XS - 19, XY + 19, XX + 19, XY + XS - 19, WHITE)

while True:
    g = gesture()
    if g == 'press':
        p = touch.pos()
        if p and p[0] >= XX - 8 and p[1] <= XY + XS + 8:
            system.exit()        # called outside the wrapper, so nothing catches it
    elif g == 'swipe_left':
        move(-1, 0)
    elif g == 'swipe_right':
        move(1, 0)
    elif g == 'swipe_up':
        move(0, -1)
    elif g == 'swipe_down':
        move(0, 1)

    # ... draw the game ...
    draw_close()
    display.flush()
    time.sleep_ms(33)
```

- Call `system.exit()` only from the main loop, never from inside `gesture()` or any other `try`.
- If the game leaves something running (recorder, HTTP server, body), stop it right before that `system.exit()`.
- A game that only needs up and down, or only taps and drags, is NOT a swipe game: keep the normal `swipe_left` exit and plain `touch.gesture()`.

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
| Score        Level         Lives  | 32px HUD
+----------------------------------------+
|                                        |
|            GAME AREA                   | 448px
|            480 x 448                   |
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

App screen (lists, tools, readouts):
```
+----------------- 480 ------------------+
| Title                          chip    | top band: title row
+----------------------------------------+
|   content card(s), full width          |
|                                        |
+----------------------------------------+
|   controls / hint line                 | bottom band: follows H
+----------------------------------------+
```

Layout rules:
- The top band (title, status) stays at the top; the bottom band (buttons, hints, page dots) is placed from `H`, not from the top.
- Widths follow the screen: cards span `W - 2 * margin`, grids fit as many columns as they can.
- A composition that sits mid-screen (a face, an empty-state message) stays together and is centred.
- Keep a 16-20px margin from every edge. Make touch targets 44px or taller.
- The panel is large and sharp: body text at size 1-2 (or `display.P16`), headings at size 3 (or `display.SG24` and up). Size 0 text is too small to read comfortably.

## Common mistakes

| Mistake | Fix |
|---------|-----|
| `import random` / `json` | Don't exist — use the workarounds above. `math` is fine |
| Using `str()`, f-strings, `.format()`, `print()` | Use `"%d" % n` formatting |
| Hardcoding 448x368 or 280x240 coordinates | This device is **480x480** — derive from `display.WIDTH`/`HEIGHT` |
| Tilt / shake controls with `imu` | **No IMU** — values are always zero. Use touch |
| Using buttons 3-4 | Only **Buttons 1 and 2** are wired |
| A feature on `swipe_right` | Never reaches the app — the OS closes the app on it. Only a four-direction swipe game takes it over (see "Swipe games") |
| Exit on `swipe_right` only | **Exit gesture is `swipe_left`** — always check it yourself |
| Swipe game (2048, snake) with the normal `swipe_left` exit | Left and right swipes close it mid-game — use the `gesture()` wrapper and a ✕ button (see "Swipe games") |
| Swipe game with no ✕ button | The player can never leave — the ✕ is the only exit there |
| Buttons as the only way to play, navigate or confirm | Touch must do everything; a button is an optional shortcut |
| Waiting for `long_press` | Not produced on this device — time `touch.touching()` instead |
| `touch.gesture()` inside a bare `try/except:` | Swallows the exit — catch `Exception` instead |
| `rtc.now()` without checking `rtc.status()` | Raises `OSError` before the first time sync |
| `buzzer.click()` for feedback | Silent here. gotchiOS does not click on taps |
| `display.flush_rect(...)` | Doesn't exist — `display.flush()` the whole frame |
| Forgot `display.flush()` | Nothing shows without it |
| Forgot `gc.collect()` | Memory runs out in long sessions |
| No `time.sleep_ms()` in loop | Starves the OS — minimum 33ms |
| `audio.record()` in the frame loop | Blocking — use `audio.rec_start` + `rec_read_into` |
| Left `http.server` / recorder / body running on exit | Stop them on both ways out (see "Cleaning up on exit") |
| Using `camera` / `body` without checking | Check `available()` first and draw a "not connected" state |
| Drawing a sprite stretched to the screen | Draw it at its own size, centred — short data raises `ValueError` |

## Template

```python
import display, touch, time, system, gc

W = display.WIDTH
H = display.HEIGHT

BLACK = display.color(0, 0, 0)
WHITE = display.color(255, 255, 255)

while True:
    g = touch.gesture()
    if g == 'swipe_left':
        system.exit()
    display.clear(BLACK)
    t = "Hello"
    display.ftext((W - display.fwidth(t, display.SG36)) // 2, H // 2 - 20, t, display.SG36, WHITE)
    display.flush()
    time.sleep_ms(100)
    gc.collect()
```

## Example: game loop

Touch steers, a tap or Button 1 fires.

```python
import display, touch, buttons, audio, system, time, gc

W = display.WIDTH
H = display.HEIGHT
c = display.color

BK = c(0, 0, 0)
WH = c(255, 255, 255)

def cw(size): return 6 * (size + 1)
def cx(t, size): return max(0, (W - len(t) * cw(size)) // 2)

best = 0
s = system.readfile('/littlefs/config/mygame_best.txt')
if s:
    try: best = int(s.strip())
    except Exception: pass

_rs = time.ticks_us()
def _rn():
    global _rs
    _rs = (_rs * 1103515245 + 12345) & 0x7FFFFFFF
    return _rs
def ri(a, b): return a + _rn() % (b - a + 1)

_bp = False
def btn_edge():
    global _bp
    cu = buttons.pressed(1)
    hit = cu and not _bp
    _bp = cu
    return hit

score = 0
alive = True
player_x = W // 2
fr = 0

while True:
    g = touch.gesture()
    if g == 'swipe_left':
        system.exit()

    now = time.ticks_ms()
    fire = btn_edge() or g == 'press'

    if not alive:
        display.clear(BK)
        t = "GAME OVER"
        display.text(cx(t, 3), H // 2 - 90, t, 3, c(255, 50, 50))
        t = "Score: %d" % score
        display.text(cx(t, 2), H // 2 - 20, t, 2, WH)
        t = "Best: %d" % best
        display.text(cx(t, 2), H // 2 + 20, t, 2, c(255, 220, 0))
        t = "Tap to retry"
        display.text(cx(t, 1), H - 70, t, 1, c(80, 80, 80))
        display.flush()
        if fire:
            score = 0; alive = True
        time.sleep_ms(33)
        continue

    p = touch.pos()
    if p:
        player_x = p[0]

    # --- Update ---
    # game logic here; on death:
    #     alive = False
    #     if score > best:
    #         best = score
    #         system.writefile('/littlefs/config/mygame_best.txt', "%d" % best)
    #     audio.tone(220, 180)

    # --- Draw ---
    display.clear(BK)
    display.text(16, 10, "Score %d" % score, 1, WH)
    display.rect_filled(player_x - 30, H - 40, 60, 12, WH)
    # draw game here
    display.flush()

    fr += 1
    if fr % 60 == 0:
        gc.collect()
    time.sleep_ms(33)
```

## Example: touch counter

Touch does everything; the two buttons are optional shortcuts for the same actions. Nothing is on `swipe_right`.

```python
import display, touch, buttons, time, system

W = display.WIDTH
H = display.HEIGHT
c = display.color

BLACK = c(0, 0, 0)
WHITE = c(242, 244, 248)
GREEN = c(52, 211, 153)
GRAY  = c(154, 161, 175)
CARD  = c(20, 22, 28)

def centred(y, text, font, col):
    display.ftext((W - display.fwidth(text, font)) // 2, y, text, font, col)

count = 0
prev = [False, False]

def draw():
    display.clear(BLACK)
    centred(28, "Counter", display.SG24, WHITE)
    display.rrect(40, 110, W - 80, 200, 24, CARD)
    centred(110 + (200 - display.fline(display.SG72)) // 2, "%d" % count, display.SG72, GREEN)
    centred(H - 84, "tap: +1    swipe down: -1", display.P16, GRAY)
    centred(H - 52, "swipe up: reset    swipe left: exit", display.P16, GRAY)
    display.flush()

draw()

while True:
    g = touch.gesture()
    if g == 'swipe_left':
        system.exit()

    changed = False
    if g == 'press':
        count += 1; changed = True
    elif g == 'swipe_down':
        count -= 1; changed = True
    elif g == 'swipe_up':
        count = 0; changed = True

    for i in (1, 2):                    # shortcuts: button 1 = +1, button 2 = -1
        cur = buttons.pressed(i)
        if cur and not prev[i - 1]:
            count += 1 if i == 1 else -1
            changed = True
        prev[i - 1] = cur

    if changed:
        draw()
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
    g = touch.gesture()
    if g == 'swipe_left':
        camera.stop()
        system.exit()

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
        centred(H - 56, "tap to shoot", display.P16, DIM)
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

BG  = c(0, 0, 0)
FG  = c(240, 240, 240)
DIM = c(150, 150, 150)
GN  = c(120, 200, 130)
RD  = c(232, 75, 74)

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

def gesture():
    try:
        return touch.gesture()
    except SystemExit:        # the OS is closing the app
        http.server.stop()
        system.exit()

http.server.register("GET", "/", page_home)
http.server.register("GET", "/api/info", page_info)
http.server.start(PORT)

while True:
    g = gesture()
    if g == 'swipe_left':
        http.server.stop()
        system.exit()

    ip = wifi.ip()
    display.clear(BG)
    display.text(16, 16, "HTTP SERVER", 2, FG)
    if ip:
        display.text(16, 80, "http://%s:%d/" % (ip, PORT), 1, GN)
    else:
        display.text(16, 80, "No WiFi", 1, RD)
    display.text(16, 140, "GET  /            HTML", 1, DIM)
    display.text(16, 170, "GET  /api/info    JSON", 1, DIM)
    display.text(16, H - 60, "Hits: %d" % hits, 2, FG)
    display.flush()

    time.sleep_ms(100)
    gc.collect()
```
