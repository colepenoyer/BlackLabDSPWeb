---
layout: page
title: Preamp Gain & Clipping
permalink: /preamp/
---

The preamp is where Fluke first adds distortion. The Gain knob controls how hard the guitar signal hits the clipping stages.
The Hard Clip switch changes how those stages shape the peaks.

## What the Gain knob does

Turning Gain up increases the signal level before clipping. More of the waveform reaches the nonlinear part of the circuit model,
so the shape of the waveform changes. Master comes after preamp clipping and sets how much level reaches the EQ and power amp.

## Hard and soft clipping

With Hard Clip on, Fluke runs two gain stages at four times the normal sample rate. A filter between the stages shapes what reaches
the second stage, which clamps peaks at ±0.9.

With Hard Clip off, Fluke uses two `tanh()` stages to round the peaks gradually.
This gives the signal a different transition into saturation as Gain increases.

## Development decisions and testing

My first clipping implementation sounded unnatural when I played
through it. It produced distortion, but it didn’t respond like the
high-gain amp I was aiming for. I started paying closer attention to
how the sound changed when I picked lightly, dug in, and backed off
again. The feel under my picking hand became part of how I judged
the design.

I realized that with one clipping mode, the Gain knob would take me
through different amounts of the same basic response. I wanted two
distinct playing feels, so I gave each mode a different goal.

For **Hard Clip**, I wanted an aggressive sound that still let me
hear the pick attack under heavy distortion. That gave me a reason
to shape the signal between the gain stages. Changing what reaches
the second stage changes what gets pushed hardest into clipping.

For **Soft Clip**, I wanted the breakup to build more gradually.
Picking lightly and then digging in gave me a way to judge how much
control I had over that transition while playing.





