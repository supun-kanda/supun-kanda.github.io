---
title: "Measuring Room response"
date: 2026-12-09
description: "Room acoustic treatment using your bedroom studio kit and Python"
tags: ["music", "howto"]
draft: false
---

## Abstract

I measured how my bedroom studio changes the sound, using only the kit I already had: a Scarlett Solo, a pair of HS5s and a USB mic. I play a sine sweep through the speakers, record it at my listening position, and turn that recording into the room's impulse response with a bit of Python. From that I get the frequency response, which shows where the room boosts and cuts. As a check, I convolved a dry drum loop with the impulse response and compared it with a real recording of the same loop in the room. This is my "before" picture, so I can compare it after acoustic treatment.

## Introduction

I'm preparing my bedroom studio for acoustic treatment. Before putting a single panel on the wall, I wanted to know what the room actually does to the sound, so I can compare before and after instead of guessing.

{{< figure src="/images/room-snapshot.jpeg" alt="Room Setup" caption="Room Setup" width="50%" >}}

As you can see, this room is not acoustically treated. And therefore, it is difficult to have a sound judgement in a mixing process.


There are tools for this already. REW is free and does it well. But I wanted to understand how it works, so I built my own measurement in Python with the kit I already had: an audio interface, a pair of monitors and a USB mic. All the code is in [this Jupyter notebook](https://github.com/supun-kanda/mir_research/blob/main/experiments/room-response/impulse-response.ipynb) if you want to follow along.

The idea is simple. Play a known sound through the speakers, record it at my listening position, and work out what the room changed. From that I get three things:

- the **impulse response**, which is what the room does to a single click
- the **frequency response**, which shows the boomy and missing frequencies
- the **reverb time (RT60)**, which is how long the room keeps ringing

As a bonus, I can take any dry recording and hear what it sounds like in my room.

## Why not just use REW?

Fair question. REW is free, and it's better tested than anything I'll write. But doing it in Python gives me three things.

**I can hear my room, not just see it.** The impulse response holds everything the room does: the modes, the reflections and the reverb. Convolve a dry track with it and I hear the boomy bass notes and the smeared transients for myself. After treatment, I can play the same track through the old and new impulse responses and compare by ear. REW only shows me graphs.

**I understand what I'm measuring.** The sweep, the inverse filter and the smoothing are all mine. So when a curve looks wrong, I can tell whether it's the room, the mic or my method.

**It's repeatable and reusable.** The whole measurement is code in git. After the panels go up, I rerun the same notebook and get a fair before-and-after. And the impulse response is just an array, so I can reuse it in my convolution experiments, or to add real room sound to audio for my research.

One tip: listen to the convolved audio on headphones. On the speakers, the room gets added twice.

## Component Diagram

<iframe frameborder="0" style="width:100%;height:563px;" src="https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=xyz.xml&dark=auto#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"></iframe>


The kit:

- Computer running Python with `sounddevice`
- Focusrite Scarlett Solo (2nd gen) driving 2 × Yamaha HS5
- Samson C01U Pro USB mic at my ear position

The Scarlett and the Samson are two separate USB devices, and each one has its own clock. If you play on one and record on the other, the two drift apart by a tiny amount, which smears the result. To avoid that, I joined them in an **Aggregate Device** in Audio MIDI Setup. Python sees one device with one clock: input channel 1 is the Samson, and outputs 3–4 are the Scarlett.

One gotcha: don't play through the Samson's headphone out. It carries the mic monitor, so the mic would hear itself.

What I'm measuring is the whole chain: interface → speakers → room → mic. The Samson isn't a calibrated measurement mic, so its own colour is in the result too. That's fine for comparing before and after treatment, because the mic stays the same and cancels out.

## Getting started with sounddevice

The first step was getting familiar with the Python `sounddevice` library: recording from the laptop and playing it back.

The second step was `playrec`, which plays and records at the same time. That's the core of any measurement like this.

The third step was managing devices and channels, which is where the aggregate device came in.

The fourth step was adding clicks to the test signal so I could line up the played and recorded signals and check for delays.

## The test signal

<iframe frameborder="0" style="width:100%;height:313px;" src="https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=02-test-signal.drawio&dark=auto#R5VtZb+M2EP41AtqHGBR1WH7Mse0+tGjRLNBnWqJsIpLoUnTs7K/vkKJsXXaUXegw4gSJODxmxG8+iuKMLecxPcYsoZbzxUL3Fkbq13mMGNkIkkKBRZbzZGGM8J2kubzL2SYjCQigLiMpLWq/QRUIykokWUoTllHVrjpyOX56/F2Q3fZPHlHVPDoWw2DkucXQ0VshsW3VRUk2ojTFPgue2XdjgV0227OI5rWGkvNEsl1dGPIso6GsyYgQ/FBvFvOkrnVHNrQleA5J0pb+yyK5LW/DX50rvlK22RrVAV4WFSkpG5s7ybck4oeKqD2R5XQKzuXF6vOcP9IkqUJa6LHwbx/ve7pNQTP588OFHeMZUS7fyrmV9Ah1D1uZJiCw4ZIk4HFwHUIvKkDwSoVkgMa9qUhZFKnuD4ctk/R5R0I11gGcD2Qxz6TxILs6WkJj2ah2oFzY80qSvbHHwn6iGq7hYqMuGjQoamFCTg2g8pc415MAAyDXXcBdopev3y38CBe2vXA9NYD2WkmSX41OuCt6rEzL9QmusIzylErxBuVtxekcg9Xh7KEuMrJSTWCYaIiIPePAxBBkcxq6L+rQxgD/cf/AffxD8H0WUdUFXUC84joaXdNXl1mSPPKECz2WE3vqB+S5FPyFVmp8/Wn4B+ryD3uBCjCHwNBrY7i8DqHjTAqhMzqEQUjDsAvCdeC5HuoD4f1o4GG8cGvwYW9W8LlzWKFV+SKOFU9o4agf+QkLXwZiI/ZagAZ1NkKTBa4DiiYF1LvNJdUbdUm1kVdHcekvZkVLf2wUI0KDuHNV9cOAruM+KNLjjmdgL9MvC/mB0t1pLyXKvZK+Z7UzQtYXbAW+tVKjaOlpwzSuMzilzKhxAntezrAcndJxjLsfsZG/9r1elI5oSNTkS8KSDi8YeQ9lu3WMl87MMA5ucRv1MBp+xStVBcBgOTMAV30AnO1GCnbxE2+kAs9pAjrtRqo8erq1ndS4C2vj5XRlewtvTrS0DWQ0ah3wXYOVZtG9OjaEUgZ7mjqMrUn/wakVNCGSvdbt6pqmPmOfNfzNWSaty+cFQQOQnO9FSE2vfph8VOWqoVISsaHyB1QaZzhN4qCu0+t0aowl/SrjB+Q7bvO9sVe2y/PDS0iPzHbns7O94+VleL53KL1Nxs/mNOwq4/EiwFOS3vFapyUT09777LTveJ8dnvYdSm+T9r1O2yan/XJi2i/R3Gi//Oy07zgFGZ72HUpvk/a9ztwmp/1qYtoH7txov/rstF8FrVOW4WnfofQmaV96/MxpX0kamob3Kx+9h/fIyUKzyCZrHLGfoqMtAGNB/9vTLNTLAsupyv5S6w78DSV5VRdkzfeKYRQsUs3QkGHwDsTfj3y62J0U8tkcwdWiKoGP1l2QC85Vcq0OfSq41zTmQgGdEvECdmA0UMSsI/Pv/Yin606Lba/MsXxLdlQ/suUluCq4r0n4stEhmb/2UmcqF/LcoOl2xrrh0xV0WemP1UogbfqS5MqKHIxi2eYP3eYpOEv+MTBVRN9Uj6dmPOfCPqSRjKqjdJ1JqI6afxW1QqlyPj1VdxmHpUe54l6oJFaVXUHSnV5rgqJYhv1A4hSrDyKAiWwH7Vu21FI82raUirxCET6ZFpNI2cQy6KNXwKYm3TuLCsKgbbFaRiyOqfYVY7T6D1hLNWTOtd9ou01Xqv+GBLTAC76KQzkPUrNS2cGOVFXvd8MwctlmpIfrjGxGSdwxHq+6zYXE8nIXds7hr399AGrLbxAUFabD+ZsG/wM="></iframe>
The test signal has three parts.

**The sine sweep.** A sine wave that glides from 20 Hz to 20 kHz over 5 seconds. It's an exponential sweep, which means the frequency doubles at a steady rate:

```
f(t) = f1 · e^(t/L)        L = T / ln(f2/f1) ≈ 0.724 s
```

So every octave gets the same time, about 0.5 s each. I generate it at amplitude 0.5 with 20 ms fades at each end, so it doesn't start or stop with a click.

**The clicks.** 10 ms bursts of white noise. Two before the sweep (marker A) and three after it (marker B). They make it easy to find the start and end in the recording, and the different counts mean I can't mix them up.

**The silence.** 2 seconds after the sweep, so the room can finish ringing before marker B. That tail matters: it holds the reverb I want to measure.

<audio controls src="/audio/dry-signal.wav"></audio>

{{< figure src="/images/dry-signal.png" alt="Dry signal waveform" caption="The dry test signal" >}}

## Recording

```python
rec = sd.playrec(play, fs, device=device, input_mapping=in_ch, output_mapping=out_ch, dtype='float32')
sd.wait()
rec = rec[16000:, 0]
```

Two things I learned here.

**Watch the level.** My first take was clipped, so I had to bring the mic gain down and record again. A clipped recording is useless for this, because the maths assumes the chain is clean. I print the peak after every take. Around −6 dBFS is a good target, and anything at 0 is clipped. My final take peaked at -13.2 dBFS: on the quiet side, but clean.

**Latency.** The recording starts slightly before the sound comes back from the speakers, so I drop the first 16,000 samples (about 0.36 s).

<audio controls src="/audio/sweep-recording.wav"></audio>

{{< figure src="/images/recording.png" alt="Recording waveform" caption="The Recording signal" >}}

## From recording to impulse response

<iframe frameborder="0" style="width:100%;height:682px;" src="https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=03-processing-pipeline.drawio&dark=auto#R3Vtbb6M4FP41SDMrteISCDw2nXa70q40mlbamaeRAwewajBrnCbZX7+2scMlTJWmm0uTVgk+vp/v87GPbSzvtlilmIDl3Vn2jeXa8t+7TTDKGCpEACeW98VyXdu7qhiNoa5xmV1VuAKCSxARIk2JCmhSfd0kEeJuom7xppJi9TtDVf4XTYAISbJqygg8e9KUm6wbiRvadiPJmGmP0woe8b+6esckW+AE6l5CTinhuOoLY1qWEPOeDDFGl/1kKSX9WiuUwZbgMUZkW/o3TniupU4QtREPgLNcVx260yaiQCax7kmdo4QuO6JtRRp1Mkr5L6Nbnd8CIV1cm3os9/7teTfdZFDy9xcXj5SnRTVfG90yuigTkFkcy5stc8zhsUKxjF0KOglZzguio1Na8kedV4UxIbeUUKbK8hIfwmQi5DVn9Bk6MaE794JAxDT1vyCy0PVzqLlsEc5KJFu/styAiNbO5kw8ZfLpU70EqFRHZ5JlBMfP9WddEjAOq07nXldTZ6wALYCztQjnHeoEWuPLDs+MTFdz5Ti+lqwNE/UIQ5ro2abwXdETaTSAb8fZPTbO4Aikp2M4R8HUQ6M4VwStNxAyiClLxpBOrmVCEf95O7auAD0Dq2Uxd64VBlYkKxEDtRiIChwfhh7TEXqEA3pEkwE77OiU7PCOzY40Td04HmNHEswDf5QdDSGaeW59vJHtD6CbOgPoTjuwJ0eHLoxhHLp56E+EtkagSwR05QslL7A9YvOf6UJ1SSWVyNq/SXX/xOXL8VCeDlD2vbNC2T9DlLsljKIuABSWGGQj9eSsQR1SgIFJuJIKuPWsSCzObLD8u0/KZIfCZIsVwP2fIxa/pKxABKvsnIovqcRkdhjqhHtQx52clDrB0Vd4CMJ0lDpBHMI8HaPKEpdyzb0FrpzNLT1vSxKIcWAXm8ndtm4C1fOZcy1j6tPZC++87MX0I4COi2pB1LhlUFe0VI/5+WB44oEbHt3m+/JvFEP1GcPw/v6pGYHiW7Tu3ruiMUcvyugXwjvO1XptOKy76/CUwT8LKON1jwenWpj70z4HvOikHIg+Agce45xRSIDJlpccMoY4puXrsEMJLJMIibVh4/V1Ir89yfG65fk9NYoy6wPvQP79LjzxJmfFE+OTnDdRWifATpTW0SLBVGlaKFrZ/tcoU8vmy8mf4GdZBhZLQjH/e14km6HIJ74KZUiUv38sckRDcgR9cvjeSb175+ibfPu49w0jOk7+IdDzR9AbOvjDoR0Ep0VPb91BsrUBvg0nXbDYDLZtiGURBjXKeE4zWiJy10pnLQnsPuBQJjdyl14E54TGzxtszWa7gGZG0BzIDMXPmSqnTwjx2cDOEctAN91sTXaosCfQDIiYeF76WjoRaN6eoLkfBDTvEkGb7Amad46gwQrz76ZM8fxDVnXt69CXla5ZBdZWdwunB/Tk6EDvUnZbw1cqlpwd6+0Pd9aHTlyDnM62G6165Np06aBU9Pek4uQcqThCq+AS7UdwSTO1sR+tzfjRsSbj9kP0kq2/dwMdqyODbTYVesXu+FsEqeWVB9d+slyBkp06+vd/JY6xIva1Y+4HnIhL0z255J8jl85iXjkCaOGeoAUfBLTpJYIW7Qna9BxBa622u7vZHkE6vECkZcwlIv0uoKNLBNq5TKCn70La7BEfCGq9dBKGJ3pl5fQW505oT50MmHIq6bPVbyulbf/QUXSGO/jmCuyu/uBbK/Cne1WghkKjivd5xpPBxaWJM9jX/BCesbv3duhZelnHH6cnMsk7XTHksOJ9PSOCs1I8xyIXCOXN5IkAjhG50REFThIF1diJhTqmaK6qO+bYYuxqgqmFQMrHzyZoJQ+YeC490AcRe/8gOmQnuOaCOOqw0/7jW5MEyUFHUJmInzmklMEmZ3Od5RAHG2P3G7bOLIcGwD48I1SaX1yTN2ajfSOh/0aEiDUvRTQROkP78sR/"></iframe>
The room acts like a filter. Whatever I play, the mic hears it smeared by the room. If x is the sweep and y is the recording:

```
y = x * h
```

where `*` is convolution and h is the impulse response. h holds everything: the direct sound, every reflection, and the decay.

To get h back, I convolve the recording with an **inverse sweep**, a method from Angelo Farina [[1]](#references). That's the sweep reversed in time, with a decaying envelope:

```python
L = T / np.log(f2 / f1)
x_inv = x[::-1] * np.exp(-t / L)           # time-reverse + −6 dB/oct envelope
```

<!-- diagram: diagrams/04-inverse-filter.drawio -->

Why the envelope? Because the sweep spends equal time on every octave, it puts more energy per Hz into the low end. Reversing it alone would make the result bass-heavy. The decaying envelope tilts it the other way, so sweep times inverse comes out flat.

Then I normalise `x_inv` so the sweep times its inverse sits at exactly 0 dB between 100 Hz and 10 kHz. After that, the response I measure reads as the chain's real gain in dB.

One rule: the inverse must use the same `T`, `f1` and `f2` as the sweep I played. If they don't match, the frequencies don't line up and the result smears.

```python
h_full = fftconvolve(rec, x_inv)
```

## Impulse response

<!-- diagram: diagrams/05-ir-windowing.drawio -->



<!-- image: impulse response plots (impulse-response.ipynb, cell 16) -->
<!-- {{< figure src="/images/room-ir.png" alt="Impulse Response" caption="Impulse Response" >}} -->

<audio controls src="/audio/room-ir.wav"></audio>

This is the impulse response itself. It should sound like a short clap in the room.


## Frequency response

The FFT of the impulse response gives the frequency response: how much each frequency is boosted or cut on its way from the interface to the mic.


The raw curve is very jagged. Every reflection interferes with the direct sound and cuts narrow peaks and notches into it. Most of that detail you can't hear, and it hides the overall shape.

**1/3-octave smoothing.** So I smooth it. Each point becomes the average over a window one-third of an octave wide around it. The window is a fixed *ratio*, not a fixed number of Hz:

```
centre     window            width
100 Hz     89 – 112 Hz       ~23 Hz
1 kHz      891 – 1122 Hz     ~230 Hz
10 kHz     8.9 – 11.2 kHz    ~2.3 kHz
```

On a log frequency axis those windows are all the same width, which matches how we hear pitch: 100→200 Hz and 5→10 kHz both sound like one octave.

I average in power, not in dB. Averaging dB values lets one deep, narrow notch drag the curve down further than it sounds.

The prefix sum is a small speed trick. With `c[k]` holding the sum of the first k values, the sum over any window is just `c[b] − c[a]`, so there's no loop over windows.

{{< figure src="/images/frequency-response.png" alt="Frequency response, raw and 1/3-octave smoothed" caption="Frequency response of speaker × room × mic" >}}

This is speaker × room × mic in one curve. Below about 40 Hz it falls away steeply. That's the HS5s running out of bass, not the room. Between 40 and 100 Hz the curve swings by several dB, with dips near 50 Hz and 100 Hz. The peaks and dips below about 300 Hz are mostly the room, and that's the part treatment is meant to fix.

## Hearing my room

Since h describes the whole chain, I can convolve any dry recording with it and hear it as if it were played through my speakers in my room.

```python
wet = fftconvolve(dry, h)
wet *= rms(dry) / rms(wet)                               # loudness-match for A/B
```

I match the loudness so the comparison is about tone and reverb, not volume.

Dry:

<audio controls src="/audio/drum-sample-full.wav"></audio>

Recorded in my room:

<audio controls src="/audio/drum-recorded.wav"></audio>

Simulated Output:

<audio controls src="/audio/drum-in-room.wav"></audio>

{{< figure src="/images/drum-sim.png" alt="Simulated vs Real recording" caption="Simulated vs Real recording" >}}


<!-- copy resources/drum-in-room.wav and resources/room-ir.wav from the experiment folder to static/audio/ -->

## What's next

- Measure at a few spots around my listening position and average them, so one spot doesn't mislead me.
- Put up the first panels (back wall, side walls, ceiling), measure again and compare - Currently, waiting as the cost of panels are quite high atm.
- Add a waterfall plot to see how long each bass frequency rings.
- Decide on corner bass traps based on the measurement, not on guesses. - As HS5s are not great at low frequencies, currently considering as a low priority
- Get a calibrated measurement mic eventually, so the absolute curve is trustworthy too.

## Notebook

All the code for this post, from generating the sweep to the drum simulation, is in one Jupyter notebook:

[impulse-response.ipynb on GitHub](https://github.com/supun-kanda/mir_research/blob/main/experiments/room-response/impulse-response.ipynb)

## References

1. A. Farina, "Simultaneous Measurement of Impulse Response and Distortion with a Swept-Sine Technique," presented at the 108th AES Convention, Paris, February 2000, Preprint 5093.
2. [python-sounddevice documentation](https://python-sounddevice.readthedocs.io/): playing and recording audio from Python, including `playrec`.
3. [`scipy.signal.fftconvolve`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.fftconvolve.html): the FFT-based convolution used for the impulse response and the room simulation.
4. [Room EQ Wizard (REW)](https://www.roomeqwizard.com/): free room acoustics measurement software.
