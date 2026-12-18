# APRS SAT 4.6.19

[中文说明](README.zh-CN.md)

## Why I built it

A satellite pass is a Doppler ramp. On 145.825 MHz the carrier arrives about 3.4 kHz high at AOS, crosses zero at TCA and leaves about 3.4 kHz low at LOS — roughly 7 kHz of travel in ten minutes. A radio left on one dial hears the start of the pass and the end of it badly, or not at all: the packets are there, the demodulator just is not listening where they are.

APRS SAT keeps the radio on the moving frequency while you listen and while you send. It models the pass, rewrites the tuning when the model has drifted far enough to matter, and keys the transmitter on the uplink the same model asks for.

Thanks to **Armel (F4HWN)** and the firmware contributors for the firmware and overlay-app platform that made this possible.

## APRS SAT 4.6.19

An overlay app for UV-K1 radios running **F4HWN v7.0.0 Fusion** or newer (on the v6 series, use Labs; Labs was merged into Fusion in v7). It decodes APRS the same way APRS MAP and APRS RX do — 1200 Bd AFSK, three software slicers, each with its own DPLL, NRZI and HDLC — and shows the frames it hears on the same 128×64 screen, with the two frequencies it is actually using underneath.

## The Doppler model

The pass is modelled as a circular orbit, the same geometry the community Doppler app uses, not a cosine fit:

- velocity along the line of sight, `v(t) = V · u / sqrt(u² + c²)`, with `u` = 0 at TCA and 1 at the horizon;
- `V` shrinks with altitude, `c` comes from a lookup on the maximum elevation and is altitude-corrected;
- `shift = f0 · v / c`, signed by the side of TCA, so the receiver sits **high** while the satellite approaches and **low** while it recedes.

`f0` is never a constant: it is whatever frequency the radio is on at launch, VFO or memory channel, so you can park the satellite anywhere. Satellite APRS is simplex, so the uplink is the mirror of the downlink: `RX = f0 + shift`, `TX = f0 - shift`. The transmitter is never read from a second VFO — a repeater shift left on the radio before launch would only send your beacon into the repeater input.

The VFO is rewritten once the model has drifted **500 Hz** from where the radio is tuned: about 14 rewrites on a ten-minute pass. Between rewrites the residual error stays under 500 Hz, which a 1200 Bd packet tolerates. After every transmission the receiver is forced back onto the model, because keying moves the VFO.

## Screen

Top to bottom, exactly as the app draws it:

- `APRS SAT` and the beacon countdown — or `TX` while the transmitter is keyed;
- one small row of three fields: `DUR` (pass duration), `ELEV` (maximum elevation) and `AOS`/`LOS` (rise time); the field you are editing is drawn in inverse;
- `RX` — the compensated downlink, big font;
- `TX` — the compensated uplink, big font;
- the frame: 32 glyphs a row, 5 rows.

## Installation

1. Run **v7.0.0 Fusion** or newer, in normal mode (on the v6 series, use Labs).
2. Tune the radio to the satellite's APRS downlink in FM — 145.825 MHz for the FM birds — and leave it there. That dial is `f0`.
3. Install `APRSSAT.app` into a free slot with UV Studio.
4. Run **APRS SAT** from the Apps menu.
5. Set the pass: `MENU` walks the three fields, `UP`/`DOWN` edits the hot one.
6. Your beacon comes from the radio's APRS TX profile — callsign and SSID, digipeater path (none, `WIDE1-1`, `WIDE2-1` or `ARISS`), symbol, position and comment. Set those up in APRS TX first. If the profile's callsign is blank, the app sends under the radio's own boot callsign.

## Keys

- **MENU:** next field — `DUR` → `ELEV` → `AOS`/`LOS`.
- **UP / DOWN:** edit the hot field. Duration in 30 s steps, elevation in 1° steps, rise time in 1 min steps. While a field is being edited the app transmits on the raw dial, with no Doppler shift, because the screen is showing the raw numbers.
- **PTT:** beacon now, on the uplink the model asks for at that instant.
- **1:** beacon interval — 15 s, 30 s, 60 s, off.
- **8:** re-anchor TCA to this moment, for when the pass is not where the model put it.
- **EXIT:** leave the app and hand the VFO back.

There is no separate setup page; everything is on the main screen.

## Limitations

- **The FCS is not checked.** The address shape and the `0x03/0xF0` UI PID are the only filters. That is a deliberate trade against the 4 KiB code budget: a corrupted frame can therefore be displayed, though the demodulator's three slicers make it uncommon on a clean pass.
- Frames over 160 bytes are kept up to the limit and the tail is dropped.
- Mic-E reports are not decoded; this app shows the raw frame text.
- Cross-band satellites (145 MHz up, 437 MHz down) are not modelled. `TX` is always the mirror of `RX`.
- Editing a field transmits with zero shift, by design (see *Keys*).
- While a frame is being received the housekeeping slot is skipped, up to 1.5 s, so the beacon countdown can pause briefly.
- `tune()` writes the low 16 bits of the tuning word before the high ones; across a 64 KiB boundary that is a microsecond of wrong frequency.

## Verification status

Builds at 4,048 bytes of overlay code with 1,580 bytes of assets and a 5,692-byte package, 48 bytes free of the 4,096-byte budget. Installed and used on a real UV-K1 across satellite passes: receive, Doppler rewrite, PTT and the keys all work. The build is reproducible from the source snapshot here — the resulting package is 5,692 bytes with md5 `7f5eb0108f5b031cccbf057637ea30eb`.

## Source and license

The source snapshot here is for reference; building needs the F4HWN tree and an ARM embedded toolchain.

Based on the F4HWN firmware and its APRS RX demodulator. Original notices retained. Apache License 2.0. No endorsement by the original author is implied.
