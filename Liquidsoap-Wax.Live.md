# **Overview**

Goal:

```
Turntable → Phono → Mixer/Interface → Liquidsoap → Virtual Loopback → Browser → WAX.LIVE
```

Liquidsoap adds:

* small buffer for flipping sides
* silence trimming between tracks
* soft fades
* optional level normalization
* optional gentle compression

The browser sees a virtual audio input (looks like a microphone) but is actually your processed vinyl.

This works well with one turntable.

---

# **Part 1: Hardware Setup**

Minimum hardware:

* 1 turntable
* phono preamp (standalone or built into mixer)
* small mixer (optional but recommended)
* USB audio interface (2 channel is enough)

Typical chain:

```
Turntable → Phono → Mixer → USB Interface → Computer
```

If your turntable has a built-in phono preamp, skip the external preamp.

---

# **Part 2: Liquidsoap Audio Processing**

Here is a recommended starting Liquidsoap script named `vinyl.liq`:

```liquidsoap
src = input.portaudio()

src = buffer(src, duration=20.)

src = strip_blank(src, threshold=-45., length=0.3)

src = smooth_add(start_next=1.0, fade_in=1.0, fade_out=1.0, src)

src = normalize(replaygain=true, target=0.0, src)

src = compress(src, ratio=2.0, threshold=-6.0, attack=0.01, release=0.2)

output.portaudio(device="VIRTUAL_DEVICE_NAME", src)
```

You will replace `VIRTUAL_DEVICE_NAME` in Part 3.

Run with:

```
liquidsoap vinyl.liq
```

The logic is the same across all systems. Only the loopback device differs.

The 20-second buffer gives time to flip sides or cue without sending silence to listeners. You can later lower this to 10 seconds if you want a tighter feel.

---

# **Part 3: Loopback Device Setup Per OS**

This is the only OS-specific step.

---

## **Linux (PipeWire, PulseAudio, JACK)**

Create a virtual sink:

```
pactl load-module module-null-sink sink_name=VinylCast \
  sink_properties=device.description="VinylCast"
```

Liquidsoap output line:

```
output.portaudio(device="VinylCast", src)
```

In the WAX.LIVE browser input, select:
**VinylCast.monitor**

Advantages on Linux:

* low overhead
* stable driver model
* browser sees loopback easily

---

## **macOS**

You have two good options:

#### **Option A: BlackHole (free)**

Install BlackHole 2-channel:
[https://existential.audio/blackhole/](https://existential.audio/blackhole/)

Then set:

```
output.portaudio(device="BlackHole 2ch", src)
```

In the browser input:
**BlackHole 2ch**

#### **Option B: Loopback (paid, nicer UI)**

Create a virtual device called `VinylCast` inside Loopback and route Liquidsoap to it. The browser sees `VinylCast` as a microphone.

Loopback gives visual routing, level meters, and multi-app support.

---

## **Windows**

Two reliable options:

#### **Option A: VB-Cable (free/donationware)**

Install VB-Cable:
[https://vb-audio.com/Cable/](https://vb-audio.com/Cable/)

It creates:

* `CABLE Input` (play into it)
* `CABLE Output` (capture from it)

Liquidsoap output:

```
output.portaudio(device="CABLE Input", src)
```

Browser input:
**CABLE Output**

#### **Option B: Voicemeeter (expanded routing)**

If you later mix OBS, Discord, or multiple streams, Voicemeeter helps. The routing is similar, just more knobs.

---

# **Part 4: Browser Setup for WAX.LIVE**

1. Open WAX.LIVE booth
2. Choose input device:

   * Linux: `VinylCast.monitor`
   * macOS: `BlackHole` or Loopback device
   * Windows: `CABLE Output`
3. Disable browser audio enhancements if possible:

   * Noise suppression off
   * Echo cancellation off
   * Auto gain control off

These features are good for voice but distort vinyl.

---
