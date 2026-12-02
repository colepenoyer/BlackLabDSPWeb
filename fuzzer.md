---
layout: page
title: Fuzzer
permalink: /fuzzer/
---

Fuzzer is a pedal I built into Fluke that sits before the gain stages of the amplifier, much like where you would place an actual fuzz
pedal in a signal chain.

I wanted it to have its own character rather than sounding like an extension of the amplifier's gain knob.

## Clipping

The fuzz is created using two stages of soft clipping, both of which use the same function I used when implementing the Gain stage of the
amplifier - (tanh).

The first stage introduces a bias to the signal, shifting the clipping curve so that both sides of the waveform aren't treated equally.
The second stage takes this a little further by using different clipping limits for the positive and negative sides.

This is asymmetric clipping and is responsible for much of the character of the pedal, also used In Hard clipping mode of the Amp. 

## Sustain and Gating

One thing I wanted out of this pedal was the ability to hold onto a note as it naturally dies out.

To do this, I used an envelope follower to keep track of the amplitude of the incoming signal. As the note gets quieter, I gradually
increased the amount of drive going into the clipping stages. This helps maintain the fuzz as the note fades.

The downside to doing this is that we can also end up amplifying unwanted noise. I used a gate to gradually reduce the output once the
signal gets quiet enough.

## Tone and Controls

After clipping, the signal passes through a DC blocking filter and another filter that scoops out some of the midrange.

I kept the pedal simple with just two knobs, Fuzz and Level. Both controls use parameter smoothing to avoid unwanted clicks when
making adjustments.

A lot of the development of this pedal came down to experimenting with different values and listening to how they affected the sound.

## References

There are quite a few ways to approach building a fuzz pedal in software. Here are a few resources that go into more detail about 
clipping, biasing and some of the techniques that relate to Fuzzer.

- [JUCE Waveshaping and Distortion Tutorial](https://juce.com/tutorials/tutorial_dsp_convolution/)
- [CV Fuzz by Checo Cadena](https://checocadena.com/work/cv-fuzz/)

- [ElectroSmash Fuzz Face Analysis](https://electrosmash.mas-effects.com/fuzz-face)
- [JUCE SmoothedValue Documentation](https://docs.juce.com/master/classjuce_1_1SmoothedValue.html)

