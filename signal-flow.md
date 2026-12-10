---
layout: page
title: Signal Flow
permalink: /signal-flow/
---

Here's a look at the path the guitar signal takes through Fluke,
from the incoming DI signal to the final processed output.

<div style="text-align: center; color: #dcb579; font-weight: 600; line-height: 2; margin: 40px 0;">

  <small style="color: #aeb9c9; letter-spacing: 2px;">INPUT &amp; PEDALS</small>
  <br>
  DI Input → Fuzzer → Boost → Phaser
  <br>
  ↓

  <hr>

  <small style="color: #aeb9c9; letter-spacing: 2px;">AMPLIFIER</small>
  <br>
  Preamp Compression → Gain &amp; Clipping
  <br>
  <small style="color: #aeb9c9;">
    Soft clipping / Hard clipping with 4x oversampling
  </small>
  <br>
  ↓
  <br>
  Bass, Mid, Treble → Power Amp
  <br>
  <small style="color: #aeb9c9;">Presence &amp; Resonance</small>
  <br>
  ↓

  <hr>

  <small style="color: #aeb9c9; letter-spacing: 2px;">CABINET &amp; OUTPUT</small>
  <br>
  Cabinet IR → Reverb → Audio Output
  <br>
  <small style="color: #aeb9c9;">
    Vision monitors the signal between the cabinet and reverb.
  </small>

</div>

## Processing the Signal

Each incoming buffer of audio passes through these stages within
the processBlock function. As the buffer moves from one stage
to the next, its samples are modified until the finished signal
is returned to the host.

The pedals sit before the amplifier, much like they would in a
physical guitar setup. The cabinet simulation takes place after
the amplifier stages, followed by reverb.

Vision collects a copy of the audio samples after the cabinet
simulation and before reverb. It doesn't make any changes to
the audio signal itself.

