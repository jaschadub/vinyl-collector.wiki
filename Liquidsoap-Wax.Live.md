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

# Add Fail-over to Pre-recorded Set

## Core idea: `fallback` with smart silence handling

Liquidsoap has a `fallback` operator that takes a list of sources and always plays the first one that is “ready”. If that one is not ready, it moves to the next.

We make “not ready” correlate with “nothing but silence for a while”, so:

* short silences between tracks stay on live
* long silence when you stop playing or lift the needle triggers backup
* when live has music again, it becomes “ready” again and `fallback` switches back

---

## Step 1: Define the live vinyl source

This is the branch where you already had buffer, silence trim, soft fades, etc. Here is a trimmed version focused on the logic:

```liquidsoap
# Live vinyl from your audio interface
live_raw = input.portaudio()

# Give yourself time to flip or cue
live = buffer(live_raw, duration=20.)

# Remove long dead air. Short gaps stay.
live = strip_blank(
  live,
  threshold = -50.,   # noise floor for vinyl
  length    = 0.5,    # treat at least 0.5s as blank
  max_blank = 10.0    # if blank longer than 10s, mark as "not ready"
)

# Optional: add your soft fades and processing
live = smooth_add(start_next=1.0, fade_in=1.0, fade_out=1.0, live)
live = normalize(replaygain=true, target=0.0, live)
live = compress(live, ratio=2.0, threshold=-6.0, attack=0.01, release=0.2)
```

Key part is `strip_blank` with `max_blank = 10.0`.
That means:

* silence shorter than 10 s stays in the live stream (so gaps between tracks on the LP are fine)
* if the deck is silent for more than 10 s (needle up, runout groove, you stopped), Liquidsoap treats this as the live source not being ready and allows failover

You can adjust `max_blank` higher if you want more tolerance.

---

## Step 2: Define the backup FLAC set

Now the pre-recorded DJ set. Two common options.

### One long FLAC file

```liquidsoap
backup = single("/path/to/your_dj_set.flac")
```

By default, when `fallback` first switches to this, it starts playing the set from the beginning. If it reaches the end and there is still no live source, it will go silent unless you loop or use a playlist.

### Looping playlist of FLACs

```liquidsoap
backup = playlist(
  mode="loop",
  "/path/to/backup_flacs"
)
```

That will loop endlessly through all FLACs in the directory.

---

## Step 3: Combine them with `fallback`

Now you tell Liquidsoap to prefer live, but drop back to backup when live has been silent too long.

```liquidsoap
# Fallback: always try live first, then backup
radio = fallback(
  track_sensitive = false,
  [live, backup]
)
```

`track_sensitive = false` means it can switch in the middle if needed, not only at track boundaries, which is what you want for a live/backup pair.

Switching behavior:

* When vinyl is playing, `live` is non blank and ready, so `radio` gets `live`.
* If vinyl stops for more than 10 seconds, `strip_blank` makes `live` report as not ready for a moment, so `radio` falls through to `backup`.
* When you start playing a record again, `live` has real audio, becomes ready, `fallback` returns to `live`.

You can wrap `radio` with a crossfade or slight fade to make transitions between live and backup smoother if you like.

---

## Step 4: Send `radio` to your loopback (for WAX.LIVE browser) or outputs

Replace your previous output line with something like:

On Linux with a Pulse/PipeWire virtual sink named `VinylCast`:

```liquidsoap
output.pulseaudio(device="VinylCast", radio)
```

On macOS with BlackHole:

```liquidsoap
output.portaudio(device="BlackHole 2ch", radio)
```

On Windows with VB-Cable:

```liquidsoap
output.portaudio(device="CABLE Input", radio)
```

Then in your browser / WAX.LIVE booth, choose the matching capture device:

* Linux: `VinylCast.monitor`
* macOS: BlackHole or Loopback device
* Windows: `CABLE Output`

---

## Tuning the behavior

You can shape how “sensitive” the failover is:

* **How long before FLAC kicks in if you stop playing?**
  Change `max_blank`:

  * 10.0 seconds = fairly quick
  * 20.0 seconds = generous

* **How sensitive to noise floor?**
  Change `threshold`:

  * around `-50.` is a good start for vinyl surface noise
  * if it switches to backup too aggressively, drop to `-55.` or `-60.`

* **Do you want LP track gaps to stay on live?**
  Keep `max_blank` higher than the typical gap between songs on a side.

---

## Optional: smoother transition back to live

You can smooth out the moment it jumps from backup to live by adding a crossfade or fade in/out around the fallback, for example:

```liquidsoap
radio = crossfade(radio)
```

or wrap `live` in a `fade.in`, and `backup` in `fade.out` tuning, but the basic `fallback` setup usually feels fine.

---

## Full Example Config

Here’s a full `vinyl.liq` example that:

* Uses your **live turntable** as primary
* **Falls back** to a **random FLAC** from a directory when live goes silent for a bit
* Automatically **returns to live vinyl** when you start playing again

I’ll mark the 3 spots you need to edit.

---

## `vinyl.liq`

```liquidsoap
#!/usr/bin/liquidsoap

########################################
# Basic logging
########################################
log.stdout := true
log.file.path := "/tmp/vinyl.log"

########################################
# 1) LIVE VINYL INPUT  (EDIT THIS IF NEEDED)
########################################
# Cross-platform: uses your OS default audio input.
# On Linux/mac/Windows, set your USB interface as the default input
# or replace `input.portaudio()` with a device name if you want.
live_raw = input.portaudio(id="vinyl_in")

# Give yourself time to flip / cue: 20 seconds of buffer
live_buf = buffer(live_raw, duration=20.)

# Treat long silence as "blank" so fallback can kick in.
# - threshold: anything below ~ -50 dB is silence
# - max_blank: if silence > 10s, mark this source as unavailable
# - min_noise: need 0.3s of audio to consider it "back"
live_stripped =
  blank.strip(
    max_blank = 10.0,
    min_noise = 0.3,
    threshold = -50.,
    live_buf
  )

# Gentle processing for the vinyl signal
# Soft overlap between tracks / sides
live_proc =
  smooth_add(
    start_next = 1.0,   # start next 1s before end
    fade_in    = 1.0,
    fade_out   = 1.0,
    live_stripped
  )

# Light compression for sanity (no hard squashing)
live_proc =
  compress(
    live_proc,
    threshold = -10.0,
    ratio     = 2.5,
    attack    = 10.0,
    release   = 120.0
  )

########################################
# 2) BACKUP FLAC PLAYLIST  (EDIT THIS PATH)
########################################
# Directory with lots of FLAC sets / mixes.
# Liquidsoap will pick tracks from here at random.
backup =
  playlist(
    mode = "random",
    "/path/to/your/flac_directory"
  )

# Make sure backup never totally fails
backup = mksafe(backup)

########################################
# 3) FALLBACK LOGIC: LIVE -> BACKUP
########################################
# Always prefer live_proc.
# If live becomes "blank" (silence > max_blank), fallback to backup.
radio =
  fallback(
    track_sensitive = false,
    [live_proc, backup]
  )

########################################
# 4) OUTPUT TO LOOPBACK / VIRTUAL DEVICE  (EDIT THIS NAME)
########################################
# Pick ONE of these depending on OS and comment out the others.

# Linux (PipeWire / Pulse) – using a null sink called "VinylCast"
# Create it first:
#   pactl load-module module-null-sink sink_name=VinylCast \
#         sink_properties=device.description="VinylCast"
# Then use:
# output.portaudio(device="VinylCast", radio)

# macOS with BlackHole 2ch:
# output.portaudio(device="BlackHole 2ch", radio)

# Windows with VB-Cable:
# output.portaudio(device="CABLE Input", radio)

# Default (if you just want to test with system default output):
output.portaudio(radio)
```

---

### What you need to change

1. **Backup FLAC directory**

   ```liquidsoap
   "/path/to/your/flac_directory"
   ```

   Set this to the folder where your DJ-set FLACs live. Liquidsoap will pick randomly from that directory.

2. **Output device name** (loopback / virtual cable)

   * Linux: `VinylCast` (after creating the null sink)
   * macOS: `BlackHole 2ch`
   * Windows: `CABLE Input`

   Then select the *matching capture device* in your browser / WAX.LIVE booth.

3. (Optional) **Silence window before failover**

   * `max_blank = 10.0` → ~10 seconds of silence before we switch to backup
     Bump that higher if you want longer “real” gaps on vinyl before backup kicks in.

---

Behavior in plain terms:

* When the turntable is playing, everyone hears **live vinyl**.
* If the deck is silent for ~10+ seconds (needle up, no record, long pause), the stream auto-switches to a **random FLAC set** from your directory.
* As soon as you start playing vinyl again and the signal is above the threshold for ~0.3s, Liquidsoap switches **back to live**.

