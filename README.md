# GP2040-CE Host Lighting — WebHID Tester

A single-file, zero-dependency web page that drives a [GP2040-CE](https://gp2040-ce.info/)
board's RGB LEDs live from the browser, using the **Host Lighting Protocol (HLP) 1.0**
over WebHID. It's a hand-rolled port of the transport in
[djGLiTCH/gp2040ce-hostlighting](https://github.com/djGLiTCH/gp2040ce-hostlighting)
(the reference Python library).

> ⚠️ **Test implementation.** Byte layouts were derived from the project's spec,
> `protocol.py`, and `tests/vectors/vectors.json` — but this has not yet been run
> against real hardware. Treat the first run as verification.
>
> ✅ **Shipped in GP2040-CE 0.8.0** (released **2026-12-23**). The Host Lighting add-on is
> now in a stable release, and the protocol was **renumbered `2.x` → `1.0`** for it (the
> pre-release RCs reported `2.0`). The tester is synced to the 0.8.0 `main`. Two things
> changed on the wire that this version handles:
> - **Discovery usage is now `0xFF47` / `0x0001`** (was `0x0002`). A tester still filtering
>   on `0x0002` would **not find a 0.8.0 board** — this is the one breaking change.
> - **HELLO now reports protocol `1.0`** (`[7]=1`, `[8]=0`).
>
> New surface added since the 2.x pre-release, all decoded/driven here: **reactive LEDs** —
> page **14** (pin, followed `GpioAction`, shared flag, down/up `ReactiveLEDMode`) and two
> new addressing modes, **8** (reactive LED by ordinal) and **9** (reactive LED by action);
> page **8 Summary** gained a reactive-LED count; page **4 Boot holds** grew to a 19-byte
> record with a **64-bit** pin mask; and `GpioAction` gained the absolute-analog actions
> (143–151). Everything else (command IDs, status codes, flags, pixel formats, HELLO
> offsets, CLAIM/CONFIGURE, pages 0–3/9–13) is unchanged. The simplified lighting-report
> interface is still enabled with `LIGHTING_REPORT_ENABLED` (off by default).

## Requirements

- **Chrome or Edge** (desktop). Firefox/Safari do not implement WebHID.
- A GP2040-CE board with the **Host Lighting add-on enabled** in firmware
  (shipped in **0.8.0**; the add-on is **off by default**, so it must be enabled in the build/config).
- The board must be in an input mode that exposes the vendor interface
  (XInput, Keyboard, Generic HID, or SInput). Console modes do **not** carry it.

## Running

Just open `index.html`:

- Double-click it (a `file://` page works for WebHID in Chrome/Edge), **or**
- Serve it over `localhost` if your browser blocks WebHID on `file://`:

```bash
python -m http.server 8000
```

Then browse to `http://localhost:8000/` and click **Connect device**. In the
chooser, pick the GP2040-CE Host Lighting interface (filtered by HID usage page
`0xFF47` / usage `0x0001`).

## Layout

On the first visit a short **intro overlay** ("what it is / what it does", 4 steps)
appears automatically; it's remembered in `localStorage` so it won't nag afterwards.
Replay it anytime with the **ⓘ Intro** button in the header.

Connection, Device info, and Claim sit in the left column; the Log is pinned
below them (sticky) so it stays in view in both tabs and while you scroll the
longer Advanced panels. The lighting panels are split into two tabs:

- **Basic** — Lighting (fill/clear/stage/commit) and Demo scenarios.
- **Advanced** — Targeted stage (addressing modes), Animation & brightness,
  Events & pages, Keyboard mapping, Raw command, and Reboot / input mode.

## What it does

1. **Connect** → `requestDevice` filtered on usage page `0xFF47`, then auto-sends
   `HELLO` and `GET_PAGE` (summary).
2. **HELLO** → reads magic `GPHL`, protocol version, board ID, queue limit, and
   the **capability bitmaps** — which commands, pages, pixel formats,
   addressing modes and events the firmware actually implements. The tester gates
   its UI to what's advertised (see *Capability gating* below).
3. **GET_PAGE (summary, page 8)** → LED extent, LED limit, render rate, color
   format, and grid size. The LED grid is sized from the reported extent.
4. **CLAIM** → takes the lighting with a random 32-bit token and your app name
   (exclusive by default). Stores the returned generation for later requests.
5. **CONFIGURE** → whole-frame vs overlay takeover, keepalive timeout.
6. **FILL / CLEAR / STAGE grid / COMMIT** → paint swatches with the color picker,
   then stage LED runs (≤19 RGB pixels per 64-byte report) and commit.
7. **Rainbow / Chase** → simple streaming demos.
8. **Auto-renew** → a claim is a *lease* that only a repeated `CLAIM` renews (per
   HLP 1.0 — `HELLO`/`KEEPALIVE` does **not** extend it). Auto-renew re-sends `CLAIM 0`
   with the same token/name/exclusive every ⅓ of the lease (default lease 2 s), reading
   the generation back each time, so the board doesn't fall back to onboard animations.
9. **Animation & brightness** → `SET_ANIMATION` (index, or Off = `0xFFFF`),
   `SET_ANIMATION_SPEED` (idle/pressed/case; blank = leave unchanged = `0xFF`),
   `SET_BRIGHTNESS` (step, or `0xFF` = saved step; optional Save), and
   `SET_PROFILE` (number). These apply live and are saved to flash. **Note:** only
   `SET_ANIMATION` is confirmed against a repo test vector; the other three come
   from the library's method bodies + spec with no on-wire vector, so watch the
   reply status when you run them.
10. **Raw command** → craft any command/flags/payload by hand and see the reply.
11. **Demo scenarios** → one-click test patterns (see below).
12. **Events & pages** → `SUBSCRIBE` (event mask; bit 0 = STATE_CHANGED) and a
    **page decoder**: pick a page (quick buttons for the full current map —
    Identity/State/Modes/Names/Boot-holds/Summary/Profiles/Controls/Keymap/Lights/
    Animations, or any number) and it walks the page's
    record continuations, splits by the reply's stride, and renders every field
    labeled — with enum names for actions (B1, L3…), light kinds (PLED1, Case…),
    and animation effects. Raw hex of each reply still goes to the log. See below.
13. **Keyboard mapping** → `SET_KEYBOARD_MAPPING` (profile, first record, then a
    list of HID usage codes). Count is derived from the code list (1–57). Requires
    "Allow hosts to change the keyboard mapping" in firmware + an active profile.
14. **Reboot / input mode** (danger) → `REBOOT` (gamepad / web configurator / UF2
    bootloader) and `SET_INPUT_MODE`. Both reboot the board, carry the required
    magic (`BOOT` / `MODE`), and ask for confirmation first.
15. **Log** → every TX/RX/event frame in hex, color-coded. **Copy** or
    **Save .txt** exports the log with a device-info header (product, VID:PID,
    protocol, board ID, summary) — paste it into the PR when reporting what you saw.

## Demo scenarios (test cases)

Claim first, then click a demo. **Static/pattern** demos stage once and commit;
**animated** demos stream until you hit **Stop**.

| Demo | What it does |
|---|---|
| Red / Green / Blue / White | Solid primary — check the color channels map correctly |
| Picker color | Solid in the current color-picker color |
| Off | `CLEAR` + commit — all LEDs dark |
| Rainbow | Hue spread across the chain by index |
| Gradient | Picker color fading to black along the chain |
| Alternate | Every other LED on/off — checks even/odd addressing |
| Halves | First half bright, second half dim |
| Index map | Each LED a distinct hue by its index — confirm physical ordering |
| Blink ▶ | Whole chain toggling color/off |
| Chase ▶ | A single lit LED walking the chain |
| Breathe ▶ | Whole chain fading up and down |
| Hue cycle ▶ | Whole chain sweeping through hues together |
| Theater ▶ | Every third LED lit, marching (theater-chase) |
| Walk ord ▶ | Lights each light **by ordinal**, one at a time, white (hlp-spice2x phase 2) |
| Light show ▶ | Light-aware show modeled on the reference `hlp-show`: reads page 12 and drives the board **by light ordinal** (light-run / addressing 1), grouping by kind — a hue chase across buttons (sorted by grid position), a cosine wave across case lights, a cyan pulse on turbo/player. Falls back to a moving rainbow over the LED extent if the board lists no lights. |
| Timeout test ⏱ | Modeled on `hlp-stream --timeout-test`: commits a solid frame, then goes **silent** (stops renewing the lease) and times how long the board holds the host frame before the keepalive/lease timeout returns it to its own animations. Detects the fallback by polling page 1 for the "host frame shown" flag (a read doesn't renew the lease). Leaves the claim lapsed — re-claim to continue. |

These are host-side patterns staged over the normal `STAGE`/`COMMIT` path, so they
exercise the same code the PR touches — a good quick smoke test of a build. Most
demos stage by raw **LED run** (addressing 0); **Walk ord** and **Light show** stage
**by light ordinal** (addressing 1/4), exercising the Lights page (12) and the
light-addressing path a real host like [hlp-show](https://github.com/djGLiTCH/gp2040ce-hostlighting)
uses. The light show's exact per-light hue offsets are a faithful approximation of
`hlp-show`; its chase speed, wave shape and cyan-pulse period match it.

## Addressing modes (Targeted stage)

The grid and most demos stage by raw **LED run** (addressing 0). A real host like
[hlp-spice2x](https://github.com/djGLiTCH/hlp-spice2x) also stages by other
addressing modes, which the PR's STAGE handler must resolve. The **Targeted stage**
panel exercises them:

| Addressing | Address field means | hlp-spice2x maps from |
|---|---|---|
| 1 light run | first light ordinal (+count) | — |
| 4 light | one light ordinal | a profile entry's `index` |
| 5 pin | a page-10 pin key | — |
| 6 action | a `GpioAction` (signed i16) | a control/`button` name (B1, UP, S2…) |
| 7 kind | a `LightType` (PLED1-4, CASE, TURBO…) | a `button` kind name |
| 8 reactive LED | a reactive-LED ordinal (page 14) | — |
| 9 reactive action | a `GpioAction` (signed i16) — all reactive LEDs following it | — |

Entry modes (4/5/6/7/8/9) use the entry format `[3]` addr|fmt, `[4]` count, then
`[address][RGB]` per entry — **action is a signed 16-bit value** (modes 6 and 9). Get real action /
kind / ordinal numbers from a page read or the bridge's `--list-lights`.

**Precedence (phase 7):** reproduces the hlp-spice2x `hardware_lights` precedence
check on a control that has two lights — control red → that one light cyan (the
per-light entry overrides the control) → that light black (overrides even to off)
→ cleared (both red again). Fill in the control's `GpioAction` and one of its light
ordinals, then run it.

## Testing a PR with it

Each tester flashes the candidate firmware build, opens `index.html`, clicks
through Connect → Claim → Fill/Stage/Commit and watches the board, then uses
**Copy**/**Save .txt** to attach the session log (with device fingerprint) to the
PR discussion. The hex log makes it easy to pin down exactly which frame behaved
differently between builds.

## More tools

- **Live state panel** (left column) — auto-subscribes on connect and updates on
  every `STATE_CHANGED` event: input mode, profile, player, animation, brightness,
  takeover #, holder, flags. Decoding page 1 also populates it.
- **Pixel formats** — a Format selector (RGB / RGBW / RGB565) on the Lighting panel
  drives FILL, STAGE, and the demos. RGBW sends `W = min(r,g,b)` so the white
  channel lights up; RGB565 packs red 11–15, green 5–10, blue 0–4.
- **Capability gating** — on connect the tester parses the HELLO capability
  bitmaps (`[17]` queue limit, `[18]` request flags, `[19..34]` commands, `[35..38]`
  pages, `[39..40]` addressing, `[41..42]` pixel formats, `[43..46]` events) and
  shows a one-line summary in **Device info → Capabilities**. Pixel formats and
  addressing modes the firmware doesn't advertise are greyed out (tagged `(n/a)`),
  unadvertised page buttons and optional commands are disabled with a tooltip, and
  the Conformance report **skips** (rather than fails) anything not advertised. This
  **degrades gracefully**: a build that doesn't carry the bitmaps (where the region reads
  zero) is detected and *nothing* is gated — the tool behaves exactly as before.
- **Simplified lighting report** (Advanced) — HLP 1.0 can also expose a separate,
  simplified HID interface (`lightingreport`) that is **not** HLP: a fixed report of
  3 bytes (R,G,B) per light that takes effect immediately, with no claim / stage /
  commit. It lives on a **different HID collection** (Generic Desktop, usage page
  `0x01` / usage `0x00`), so *Discover interface* does a one-time WebHID grant for it,
  then *Fill* / *Clear* write LED colors directly. It's **off by default** in firmware
  (needs `HOST_LIGHTING_ENABLED` and the lighting-report mode on — `LIGHTING_REPORT_ENABLED`,
  both default `0`), so the common
  result is a graceful **"Not present"** — which doesn't affect any HLP testing. An
  active HLP live frame overrides it, so release any claim first to see it.

  **Report-ID compatibility.** This interface follows the de-facto "Arduino HID
  Lighting" / BTools convention (Generic Desktop · Ordinal usage page `0x0A` · one
  8-bit value per light · RGB as three consecutive ordinals), the same model
  [mon/Arduino-HID-Lighting](https://github.com/mon/Arduino-HID-Lighting) uses and
  what spice2x / BTools look for — so descriptor-parsing hosts should recognize it.
  The one deliberate departure: that reference is **report-ID-less** and caps at 63
  lights (a single flat `N`-byte report), whereas the GP2040-CE firmware **always
  uses `REPORT_ID 1`** and splits every 63 value-bytes into further report IDs
  (`2`, `3`, …) to scale past 63 lights. Any host that reads the descriptor and
  respects report IDs (spice2x, BTools, the OS HID report API) handles this
  transparently; only a hand-rolled host that assumes *no* report ID and writes one
  flat buffer would be off. The tester drives the report-ID model (one OUTPUT report
  per `reportId`), so a successful Fill confirms that framing before you reach
  spice2x — verify the full split on a real chain with >63 lights.
- **Claim probes** (Claim panel) — *2nd claim (shared)* (new token under a shared
  claim), *Takeover* (claim action 1), and *Stale-gen COMMIT* (deliberately wrong
  generation → expect STALE/CLAIMED). Watch the reply status.
- **Lease renewal + observer** — the claim is a lease renewed only by repeated
  `CLAIM` (the tester re-sends `CLAIM 0` with the same token at ⅓ lease; `HELLO`/
  keepalive does not renew it). A live "Ns since renewal (lease Ts)" readout tracks it,
  and *Let lease lapse* stops renewal so you can watch the board fall back to onboard
  animations at the lease timeout. `claim()` also verifies the reply's holder token is
  ours (`held_by`) before treating the claim as held, and renewal detects takeover /
  generation-step and flags the claim lost.
- **UNSTAGE** (Targeted stage) — removes staged pixels for the chosen addressing /
  address / count and commits, completing command coverage.
- **Performance** (Advanced) — *Benchmark* measures request RTT (30× HELLO) and,
  when claimed, sustained STAGE+COMMIT frames/sec at the current LED count & format
  (the readout also notes reports-per-frame, which reflects run chunking across the
  64-byte reports). *Benchmark all formats* sweeps RGB / RGBW / RGB565 back-to-back
  and logs a side-by-side comparison plus the winner, then restores the selected
  format. It doubles as a **per-format support probe**: it pauses the periodic lease
  renewal and instead renews once between formats (so no renewal fires mid-burst to
  race the dense STAGE stream, while the lease never lapses), stages one gate frame of
  each format to read the COMMIT status, then times throughput — tolerating the odd
  dropped COMMIT (counted as `(n dropped)`) rather than discarding a format that works.
  Each format's outcome is recorded independently — `N fps` when accepted, or
  `UNSUPPORTED` / `INVALID` / `STALE` / `CLAIMED` / `no reply (timeout)` when the gate
  frame is rejected — continuing through all three and always printing the summary.
  Fewer bytes per LED (RGB565 = 2) means fewer reports per frame and usually higher fps,
  where the firmware implements the format.
- **Quality of life** — auto-reconnects to a previously-granted device on load (no
  chooser), and remembers claim name, color, pixel format, the active tab, and the
  Explain toggle in `localStorage`.

## Learning & decision aids

For a team coming up to speed on the protocol and weighing a merge:

- **Guided tour** (Advanced) — a "Learn mode" that walks the full lifecycle one command
  at a time — HELLO → GET_PAGE → SUBSCRIBE → CLAIM → CONFIGURE → FILL+COMMIT → renew →
  RELEASE — each with a *Run this step* button that fires the real command (results in
  the log). Step numbers tick to ✓ as you go. A **Plain English ↔ Technical** toggle
  rewrites every step for the reader: Plain uses friendly titles and analogies ("Ask
  permission to control the lights"), Technical uses the protocol terms. A collapsible
  **Key terms** glossary defines host lighting, claim, lease, stage, commit, and
  generation in plain English. The intro overlay also opens with a plain "what is host
  lighting?" explanation, so a first-time user who's never heard the term is oriented
  before touching anything.
- **Explain log** — a toggle in the Log header that annotates every TX/RX line in plain
  English: the command's purpose, decoded flags (`gen N · holder · keepalive · commit-after
  · no-reply`), the status meaning (e.g. `CLAIMED — not the current holder`), and payload
  for CLAIM/STAGE (action, token, addressing, pixel format). The annotations are included
  in the Copy/Save export too.
- **Claim/lease visualizer** (Claim panel) — a live `Unclaimed → Held → Lapsed/taken-over`
  state strip that highlights the current phase and shows generation, holder, and a lease
  countdown — making the lease concept (and a lapse) visible as it happens.
- **Conformance report** (Advanced) — one button runs the full matrix (handshake, claim/
  lease, all three pixel formats, the addressing modes, stale-generation rejection, UNSTAGE)
  and emits a pass/fail/skip/info table as **Markdown** to paste straight into the PR. It
  claims and releases on its own (reusing an existing claim if you hold one), and pauses
  periodic renewal while it runs. It records the advertised capabilities and
  **skips** any pixel format or addressing mode HELLO says is unsupported (so an honest
  "not implemented" doesn't read as a failure). *Copy Markdown* puts the report on the
  clipboard; the Markdown and the log export both carry the capability + lighting-report
  lines in their header.

## Page decoder

`GET_PAGE` replies carry packed binary records, and the serialization of those
pages is one of the easiest things for a firmware PR to get wrong — so the decoder
parses them instead of just dumping hex. It reads the reply header
(`[6..7]` total records, `[8]` records in this reply, `[9]` record stride,
`[10..11]` field-group mask, `[60..63]` state token), walks continuations by
re-requesting with an advancing `start` until it has all records, splits each
reply's record area (from byte 12) by the stride, and labels the fields:

| Page | Decoded fields |
|---|---|
| 0 Identity | board label, board config, platform, firmware version, version ID, build ID, build type, firmware file name (NUL-terminated strings, in order) |
| 1 State | frame/brightness/idle flags, input mode, profile, player, animation, brightness step, takeover #, saved step, dpad, holder token/name, claim flags/gen, takeover mode, keepalive, brightness-applied |
| 2 Input modes | mode, flags (lighting/detected/accepted), name, lighting iface, category, caps, USB host, auth, device type |
| 3 Enum names | enum kind, value, name |
| 4 Boot holds | kind (input mode / web configurator / UF2), input mode, profile, flags (locked), source (buttons/pins), three GpioActions, 64-bit GPIO pin mask |
| 8 Summary | extent, limit, render rate, color format, flags, brightness/speed steps, layouts, grid, profile/control/light/animation/reactive-LED counts |
| 9 Profiles | number, enabled flag, label |
| 10 Controls | key (GPIO/Hall/PCF), action (GpioAction), flags, instance(s), first LED, grid rect, first light, light count |
| 11 Keyboard map | action (GpioAction), HID code |
| 12 Lights | first LED, count, kind (LightType), flags, owner pin/action/instance, grid cell, palette |
| 13 Animations | enabled, idle/pressed/case effects (named), idle/pressed/case speeds |
| 14 Reactive LEDs | pin, followed action (GpioAction), flags (shared), down/up mode (ReactiveLEDMode) |

Any page without a field map falls back to a raw hex dump. Pages 5–7 and 15 are
free, 16–23 are diagnostics (none defined in 1.0), and 24–31 are reserved.

Enum values are shown as `n (Name)` — e.g. action `5 (B1)`, kind `1 (Case)`,
effect `3 (Chase index)` — and sentinels are spelled out (`0xFFFF` → `off`/`unlit`,
`0xFF`/`0x8000` → `none`). Field offsets for pages 1/2/8 are confirmed against the
spec and vectors; the multi-group pages (10/12/13) follow the spec's field tables,
so if a field looks off on real hardware, cross-check the raw hex in the log.

## Protocol notes (as implemented)

| Thing | Value |
|---|---|
| Discovery | usage page `0xFF47`, usage `0x0001` (HLP protocol major 1; do **not** match VID/PID) |
| Report | unnumbered, 64 bytes in + 64 bytes out |
| Framing | `[0]` command, `[1]` sequence, `[2]` flags, `[3..63]` payload (LE) |
| Reply | `cmd \| 0x80`, status in `[2]` (0 OK, 1 unsupported, 2 invalid, 3 stale, 4 claimed) |
| Event | starts with `0x80`, event number in `[1]` |
| Flags | `0x01` commit-after, `0x02` no-reply, `0x04` keepalive, `0x08` holder, bits 4-6 generation, bit 7 reserved (send 0) |
| Command ranges | `0x10–0x2F` claim-holder commands (keepalive-gated), `0x50–0x6F` reserved for new groups; a request with command `0x00` or bit 7 set is ignored |
| INVALID reply | status `2` carries the offset of the bad byte at `[3]` (shown in the Explain log) |
| CLAIMED reply | a refused non-CLAIM request returns status `4` with the current holder at `[3..24]` — token, name, generation — decoded in the Explain log |
| Generation gate | every non-CLAIM request must carry the current generation (reads included); an exclusive claim also requires the `holder` flag. The tester stamps both automatically once claimed |
| STAGE run payload | `[3]` addressing\|(format<<4), `[4..5]` first LED (LE u16), `[6]` count, `[7..]` pixels |
| Pixels | always sent R,G,B; board converts to its chain format (GRB/RGB/GRBW/RGBW) |
| HELLO caps | `[17]` queue limit, `[18]` request flags, `[19..34]` commands, `[35..38]` pages, `[39..40]` addressing, `[41..42]` pixel formats, `[43..44]` events, `[45..46]` events enabled — each a bit-N-per-id bitmap, LSB first |
| Lighting report | separate HID interface — Generic Desktop usage page `0x01` / usage `0x00`, report IDs `1..N`, 3 bytes (R,G,B) per light, 21 lights per 64-byte report, no claim/commit; off by default |

### WebHID vs hidapi

The reference library (hidapi) prepends a leading `0x00` report-ID byte and uses
65-byte buffers. **WebHID does not** — you call `device.sendReport(0, <64 bytes>)`
and the browser handles the report ID. So this code sends/receives plain 64-byte
reports with no leading byte. The hex in the repo's `vectors.json` is also written
without that leading byte, so it lines up with what you'll see in the log here.

## Known gaps / to verify against hardware

- The GET_PAGE summary parse assumes the record area begins at byte 12
  (`HEADER_RECORDS`) with `led_extent`/`led_limit`/`render_rate` as u16 at
  `+12/+14/+16`, color format `+18`, flags `+19`, grid `+26/+28`. Matches the
  `led_limit` vector; confirm on your board.
- `SET_ANIMATION`, `SET_ANIMATION_SPEED`, `SET_BRIGHTNESS` and `SET_PROFILE` are
  wired up. `SET_ANIMATION` and `CONFIGURE` match repo test vectors; the speed /
  brightness / profile layouts come from the library's method bodies + spec but
  have no on-wire vector — watch the reply status when exercising them.
- `SET_KEYBOARD_MAPPING` and `SUBSCRIBE` are wired up and vector-confirmed.
  `REBOOT` and `SET_INPUT_MODE` are source-only (no on-wire vector) and reboot the
  board — they're behind confirmation dialogs.
- Whether Chrome accepts a usage-only WebHID filter (no VID/PID) is assumed. If
  the chooser shows nothing, add a VID/PID filter — the project's udev rule lists
  `24c6:5bad`, `cafe:0001`, `10c4:82c0`, `2e8a:10c6` as examples (mode-dependent,
  user-overridable).
- **Capability bitmaps** — offsets/bit order are taken from mainline
  [OpenStickCommunity/GP2040-CE](https://github.com/OpenStickCommunity/GP2040-CE/blob/main/src/hostlighting.cpp)
  (`src/hostlighting.cpp`: `setBit`, `HELLO_*` offsets), merged via
  [#1691](https://github.com/OpenStickCommunity/GP2040-CE/pull/1691). Presence is detected
  via the HELLO-command bit being set; a build that leaves the region zero is treated as
  "not advertised" and no gating is applied.
- **Simplified lighting report** — layout is from mainline's
  `headers/lightingreport.h` / `src/lightingreport.cpp`. Because it's a separate HID
  interface that may appear as its own `HIDDevice`, discovery enumerates all granted
  devices for a Generic-Desktop (`0x01`/`0x00`) output collection and may need its own
  grant via *Discover interface*. Report/light counts are read from the WebHID
  collection info; verify the write path against a board that actually has it enabled.
