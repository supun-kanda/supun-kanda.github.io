---
title: "Mr. Robot - 405 Method not allowed - Re-imagining Sounds"
date: 2026-12-23
description: "Rebuilding the sound design of a Mr. Robot chase scene with foley, room responses and environment buses."
tags: ["sound design"]
draft: false
---

## Introduction

I took a chase scene from Mr. Robot and rebuilt its sound from scratch. Elliot and Darlene run out of a building, through corridors, a lift hallway, a fire exit and onto the street, with guards right behind them.

Here's my version:

{{< youtube rmiNPcriXdg >}}

And the original, for reference:

{{< youtube jxwbSoJl_FI >}}

In this post I go through why I picked this scene, how I recorded the foley, how I set up the project so each room sounds like a room, and what's in each environment. I've added a playback for each recorded sound along the way.

I've uploaded all my recorded sounds to Freesound on my [pbnj9 profile](https://freesound.org/people/pbnj9/), so anyone in the community can use them in their own work.

## Why this scene

- It's intense.
- There are no dialogues, so the sound has to carry the whole thing.
- I felt the sound design could be re-imagined after noticing some things to improve on as noted below.

## What I wanted to change

A few things in the original didn't sit right with me.

- **Honks over engines.** In a city, you hear the car honks more than the engines. The honks should be more prominent.
- **Sirens outside should be filtered.** When the police sirens are outside and we're inside, they should go through a low-pass filter (LPF). Walls and windows eat the highs.
- **Closer sounds should be louder.** Whatever is near the camera should be the most prominent.
- **Outside should echo.** The far buildings should give a low-feedback echo on the street.
- **Lots of Diffrent environments** There were more than five environments during the first 2 minutes of the clip. In addition, some environments had two sides separated from windows which naturally cuts higher frequencies. So, it's fun to design the sounds too.

## Assumptions

Footsteps depend a lot on the shoes, so I had to make a call on what everyone is wearing.

- The guards are wearing deck shoes.
- Elliot is wearing rubber sole shoes, based on the picture below.

{{< figure src="/images/mr-robot/elliot-shoes.jpg" alt="Elliot's shoes" caption="Elliot's shoes" width="70%" >}}

## Recording

The initial plan was to use online footstep samples and trigger them against the original video. That turned out to be difficult, because the footsteps aren't always audible in the original soundtrack, so there's nothing to line the samples up with. It was easier to perform the footsteps as foley, matching the rhythm of the steps in the video.

- **Elliot** wears running shoes, so his footsteps were recorded with Nike trainers.
- **The guards and Darlene** wear boots, so theirs were recorded with hard-soled loafers.
- **Elliot's bag** was filled with books and polythene to give it a richer sound.

In the lift scene the footsteps were recorded on a rug. Everything else was recorded on the tile floor shown in the picture.

{{< figure src="/images/shoes-bags-rug.jpeg" alt="Foley props" caption="Foley props" width="50%" >}}

From the story point of view, Elliot controls the flow and handles Darlene through the scene. Darlene is more or less the passenger in the chase. So Elliot has a lot of erratic breathing, while Darlene has a consistent, high heart rate breathing. I used a sample for Darlene, and recorded my own vocals for Elliot's breathing.

Across the whole scene, the sounds come down to:

- lift sounds
- running on a concrete floor
- door thumping, opening and closing
- traffic
- cars honking

## Workflow

This is the order I worked in:

1. Record everything.
2. Place the downloaded audio.
3. Structure folders based on the environments.
4. Time correction.
5. Gain staging: set all levels to the −18 to −12 dBFS range.
6. Level balancing.
7. Mix with room responses.
8. Master the levels with a limiter.

## Structuring by environment

After all the recordings were done, I structured the sounds into sections based on the environment they happen in:

1. Corridor
    1. direct
    2. other side
2. Lift
3. Ground floor
4. Outdoor
    1. direct
    2. other side

Each environment is a folder with its own summing track. All the summing tracks use sends to the reverb and delay buses, which are kept separately. This way, when I add a new sound to the right environment, the room properties automatically blend in. I don't have to set up the reverb again for every new sound.

```
 footsteps ─┐
 breathing ─┼──► Corridor (sum) ──► Master
 bag shake ─┘         │
                      ├──► send ──► Reverb bus ──┐
                      └──► send ──► Delay bus  ──┴──► Master
```

All the reverb and delay sends are **post fader, before pan**. The direct sound should come from the right direction, but the reverb and delay come from the room itself, so they shouldn't point anywhere.

## Server room and corridor

{{< figure src="/images/mr-robot/server-corridor.jpg" alt="Server room and corridor" caption="Server room and corridor" >}}

This room has a glass door and a concrete floor, which are both highly reflective. So the corridor has a moderate reverb.

Server rooms also have a particular noise on top of the AC, so I added that in from a few samples.

**Recorded**

- Guard yelling
  <!-- <iframe frameborder="0" scrolling="no" src="https://freesound.org/embed/sound/iframe/888636/simple/small/" width="375" height="30"></iframe> -->
  <audio controls src="/audio/guard-yell.wav"></audio>
- Glass door pounding
  <!-- <iframe frameborder="0" scrolling="no" src="https://freesound.org/embed/sound/iframe/888631/simple/small/" width="375" height="30"></iframe> -->
  <audio controls src="/audio/door-thump.wav"></audio>
- Glass door lock rattling
  <audio controls src="/audio/door-rattle.wav"></audio>
  {{< figure src="/images/rattle-door.jpeg" alt="Glass door rattle" caption="Glass door rattle" width="50%" >}}

**Downloaded**

*Server room*

<iframe frameborder="0" scrolling="no" src="https://freesound.org/embed/sound/iframe/614479/simple/small/" width="375" height="30"></iframe>
<iframe frameborder="0" scrolling="no" src="https://freesound.org/embed/sound/iframe/652477/simple/small/" width="375" height="30"></iframe>

*Zip tie*

<iframe frameborder="0" scrolling="no" src="https://freesound.org/embed/sound/iframe/34972/simple/small/" width="375" height="30"></iframe>
<iframe frameborder="0" scrolling="no" src="https://freesound.org/embed/sound/iframe/730952/simple/small/" width="375" height="30"></iframe>

*Secure door beep*

<iframe frameborder="0" scrolling="no" src="https://freesound.org/embed/sound/iframe/251341/simple/small/" width="375" height="30"></iframe>

*Glass door opening*

<iframe frameborder="0" scrolling="no" src="https://freesound.org/embed/sound/iframe/334684/simple/small/" width="375" height="30"></iframe>
<iframe frameborder="0" scrolling="no" src="https://freesound.org/embed/sound/iframe/768951/simple/small/" width="375" height="30"></iframe>


## Lift hallway

{{< figure src="/images/mr-robot/lift-hallway.jpg" alt="Lift hallway" caption="Lift hallway" >}}

This one is a comparatively small hallway, and the floor has a canvas carpet. That changes the footsteps for all three people, so I recorded them on a rug.

The AC noise is the background. The lift approaching sound is automated so it gets louder as the lift reaches the current floor.

The sequence at the lift stop goes: lift opens, steps, door closes, and the guard sighs.

My own room has dimensions similar to this hallway, so I used its acoustics here. I convolved the raw ground recording with the impulse response I measured in my room (see [Measuring Room response](/blog/room-response/)), which gives the sound as it would be heard in that space. In the final mix, this in-room version is blended with the dry signal.

*Raw (dry) recording*

<audio controls src="/audio/mr-robot-ground-raw.wav"></audio>

*My room's impulse response*

<audio controls src="/audio/room-ir.wav"></audio>

*Convolved with my room's impulse response*

<audio controls src="/audio/mr-robot-in-room.wav"></audio>

**Downloaded**

*AC*

<iframe frameborder="0" scrolling="no" src="https://freesound.org/embed/sound/iframe/512361/simple/small/" width="375" height="30"></iframe>

*Glass door opening*: same as the corridor.

*Lift approaching and door opening*

<iframe frameborder="0" scrolling="no" src="https://freesound.org/embed/sound/iframe/530998/simple/small/" width="375" height="30"></iframe>

*Lift beep*

<iframe frameborder="0" scrolling="no" src="https://freesound.org/embed/sound/iframe/91926/simple/small/" width="375" height="30"></iframe>


## Fire exit stairway

{{< figure src="/images/mr-robot/fire-exit-stairs.jpg" alt="Fire exit stairway" caption="Fire exit stairway" >}}

By the looks of it, this is the fire exit stairway. It has metal fences and concrete steps, and both are highly reflective. Being more than four storeys, it's also a large hall vertically.

So everything here goes through a heavy reverb. I used a plate reverb and a delay to match the size of the hall, and added heavy breathing on top.

**Recorded**

- Darlene: footsteps
  <!-- <iframe frameborder="0" scrolling="no" src="https://freesound.org/embed/sound/iframe/888629/simple/small/" width="375" height="30"></iframe> -->
  <audio controls src="/audio/darlene-footsteps-fireexit.wav"></audio>
- Elliot: breathing
  <!-- <iframe frameborder="0" scrolling="no" src="https://freesound.org/embed/sound/iframe/888632/simple/small/" width="375" height="30"></iframe> -->
  <audio controls src="/audio/elliot-breathing-fireexit.wav"></audio>
- Elliot: footsteps
  <!-- <iframe frameborder="0" scrolling="no" src="https://freesound.org/embed/sound/iframe/888634/simple/small/" width="375" height="30"></iframe> -->
  <audio controls src="/audio/elliot-footsteps-fireexit.wav"></audio>
- Elliot's bag shaking
  <!-- <iframe frameborder="0" scrolling="no" src="https://freesound.org/embed/sound/iframe/888628/simple/small/" width="375" height="30"></iframe> -->
  <audio controls src="/audio/bag-fireexit.wav"></audio>
- Touching the metal fence
  <!-- <iframe frameborder="0" scrolling="no" src="https://freesound.org/embed/sound/iframe/888637/simple/small/" width="375" height="30"></iframe> -->
  <audio controls src="/audio/metal-fence-fireexit.wav"></audio>
  {{< figure src="/images/metal-fense.jpeg" alt="Metal fence" caption="Metal fence" width="50%" >}}

## Ground floor

{{< figure src="/images/mr-robot/ground-floor.jpg" alt="Ground floor" caption="Ground floor" >}}

This is a moderately large hall with central AC running, and a large glass window facing the urban street.

I imagined the rest. The AC noise and the traffic noise are in. Everything happening outside is low-pass filtered, because the windows and walls are sealed for the AC, and they suppress the higher frequencies.

**Downloaded**

*Car approaching*

<iframe frameborder="0" scrolling="no" src="https://freesound.org/embed/sound/iframe/16988/simple/small/" width="375" height="30"></iframe>
<iframe frameborder="0" scrolling="no" src="https://freesound.org/embed/sound/iframe/71741/simple/small/" width="375" height="30"></iframe>
<iframe frameborder="0" scrolling="no" src="https://freesound.org/embed/sound/iframe/16990/simple/small/" width="375" height="30"></iframe>
<iframe frameborder="0" scrolling="no" src="https://freesound.org/embed/sound/iframe/198523/simple/small/" width="375" height="30"></iframe>

*Car brake*

<iframe frameborder="0" scrolling="no" src="https://freesound.org/embed/sound/iframe/737192/simple/small/" width="375" height="30"></iframe>

*Car doors*

<iframe frameborder="0" scrolling="no" src="https://freesound.org/embed/sound/iframe/643122/simple/small/" width="375" height="30"></iframe>

*Police*

<iframe frameborder="0" scrolling="no" src="https://freesound.org/embed/sound/iframe/746302/simple/small/" width="375" height="30"></iframe>

*Man falling*

<iframe frameborder="0" scrolling="no" src="https://freesound.org/embed/sound/iframe/547583/simple/small/" width="375" height="30"></iframe>

*Main door opening*

<iframe frameborder="0" scrolling="no" src="https://freesound.org/embed/sound/iframe/330274/simple/small/" width="375" height="30"></iframe>


## Fire exit, ground floor

{{< figure src="/images/mr-robot/fire-exit-ground.jpg" alt="Fire exit, ground floor" caption="Fire exit, ground floor" >}}

I imagined this to be a small passage connected to the fire exit stairway from before. Being concrete, it's a small room with reflective walls.

The door rattle had to match the picture exactly, and I couldn't find a matching material to record. So I recorded both a wooden door and an aluminium door to the foley, and combined them, cutting the mids of the wooden door recording.

**Recorded**

- Elliot: breathing
  <!-- <iframe frameborder="0" scrolling="no" src="https://freesound.org/embed/sound/iframe/888633/simple/small/" width="375" height="30"></iframe> -->
  <audio controls src="/audio/elliot-breathing-ground.wav"></audio>
- Guard letting go
  <!-- <iframe frameborder="0" scrolling="no" src="https://freesound.org/embed/sound/iframe/888635/simple/small/" width="375" height="30"></iframe> -->
  <audio controls src="/audio/guard-letgo-ground.wav"></audio>
- Door rattle: wooden door
  <!-- <iframe frameborder="0" scrolling="no" src="https://freesound.org/embed/sound/iframe/888639/simple/small/" width="375" height="30"></iframe> -->
  <audio controls src="/audio/wooden-door.wav"></audio>
  {{< figure src="/images/wooden-door.jpeg" alt="Wooden door" caption="Wooden door" width="50%" >}}
- Door rattle: aluminium door
  <!-- <iframe frameborder="0" scrolling="no" src="https://freesound.org/embed/sound/iframe/888630/simple/small/" width="375" height="30"></iframe> -->
  <audio controls src="/audio/aluminium-door.wav"></audio>
  {{< figure src="/images/aluminium-door.jpeg" alt="Aluminium door" caption="Aluminium door" width="50%" >}}
<!-- - Aluminium door thump
  <iframe frameborder="0" scrolling="no" src="https://freesound.org/embed/sound/iframe/888627/simple/small/" width="375" height="30"></iframe> -->
- Door rattle: both combined
  <audio controls src="/audio/mixed-door.wav"></audio>

**Downloaded**

*Car approaching*: same as the ground floor.

*Bag drop*

<iframe frameborder="0" scrolling="no" src="https://freesound.org/embed/sound/iframe/438988/simple/small/" width="375" height="30"></iframe>

*Darlene breathing*

<iframe frameborder="0" scrolling="no" src="https://freesound.org/embed/sound/iframe/73147/simple/small/" width="375" height="30"></iframe>


## Outside

{{< figure src="/images/mr-robot/outside.jpg" alt="Outside" caption="Outside" >}}

In this scene Elliot starts running away into the distance, and the camera slowly rises above. The traffic noise and the city walla make up the soundscape, and as the camera rises, they slowly fade down.

The long rows of buildings help here too. They give a low-feedback delay, which is also in the mix.

**Recorded**

- Guard yelling "Stop!"
  <!-- <iframe frameborder="0" scrolling="no" src="https://freesound.org/embed/sound/iframe/888638/simple/small/" width="375" height="30"></iframe> -->
  <audio controls src="/audio/stop.wav"></audio>

**Downloaded**

*City*

<iframe frameborder="0" scrolling="no" src="https://freesound.org/embed/sound/iframe/325506/simple/small/" width="375" height="30"></iframe>

*Car honk*

<iframe frameborder="0" scrolling="no" src="https://freesound.org/embed/sound/iframe/569613/simple/small/" width="375" height="30"></iframe>
<iframe frameborder="0" scrolling="no" src="https://freesound.org/embed/sound/iframe/164627/simple/small/" width="375" height="30"></iframe>

*Urban walla*

<iframe frameborder="0" scrolling="no" src="https://freesound.org/embed/sound/iframe/99813/simple/small/" width="375" height="30"></iframe>


## Mastering

The final mix was mastered to an integrated loudness of **-22 LUFS**, with the true peak capped at **-1.0 dBTP**. LUFS measures how loud the whole piece sounds over its full length, and the true peak ceiling stops any peak from clipping once the audio is converted or compressed for playback.


## References

1. Original scene: [Mr. Robot on YouTube](https://www.youtube.com/watch?v=jxwbSoJl_FI)
2. My version: [YouTube](https://www.youtube.com/watch?v=tlk-ejX3-KE)
3. All downloaded samples are from [Freesound](https://freesound.org/), linked in each section above.
