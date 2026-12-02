---
layout: page
title: Cab Convolution
permalink: /cab-convolution/
---

One of the biggest differences I heard while working on Fluke was what happened when I turned the cab off. 
The distortion was still there, but there was a lot more fizz on top. Turning the cab back on gave me more of the sound I 
associate with putting a mic in front of a real guitar amp.

## What a cab IR does

IR stands for impulse response. A cab IR is a short audio file that captures how a speaker, cabinet, and mic respond to sound.
The mic position is part of that capture too.

Convolution is how I apply that response to the guitar signal. The way I picture it is that every sample of the guitar makes a tiny copy
of the IR, scaled by the level of that sample. Those copies overlap and add together. When you play through it,
you hear your guitar with the sound of that mic'd cab.

## How I did it in Fluke

I used JUCE's `dsp::Convolution` class in `PluginProcessor.cpp`. Fluke loads a mono WAV that's built into the plug-in.
I set JUCE to trim silence and normalize the IR when it loads. The cab runs after the power amp and before the reverb,
and there's a Cab switch so I can hear it both ways.

JUCE splits the IR into smaller chunks and uses an FFT to do the math in the frequency domain. That gives it a more efficient way to 
handle longer IRs. The default JUCE setup also lets Fluke run the cab stage without adding processing latency there.

[JUCE convolution documentation](https://docs.juce.com/master/classjuce_1_1dsp_1_1Convolution.html)

## How cab IRs are recorded

One way to make a cab IR is to play a sine sweep through the speaker and record it with a mic. The sweep goes from low to high,
so you can hear how the setup responds across a wide range of frequencies. Deconvolution uses the original sweep as a reference to
isolate the response of the cabinet and microphone from the recording. The result is a short waveform that soundslike a click when played
on its own.

## Recording my own

For my own captures, I used my G12-75 speaker. I wanted to hear what a speaker I already knew would sound like as an IR.

## What I've learned

The thing that surprised me was how much of the guitar tone gets shaped after the distortion. The amp changes how the signal breaks up,
and the cab and mic shape what you hear coming out of it. It also made me think more about where the mic goes.
The same speaker can sound brighter or darker just from moving the mic across the cone.


