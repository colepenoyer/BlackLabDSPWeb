---
layout: page
title: Phaser
permalink: /phaser/
---

One of the sounds I wanted to have available in Fluke was that classic sweeping phaser sound that Eddie Van Halen got out of his MXR
Phase 90.

I wasn't necessarily interested in recreating the circuitry of the original pedal, but I wanted to understand how it worked and how I
could achieve a similar sound digitally.

<div class="vision-section" markdown="1">
<div markdown="1">

## All-Pass Filters

The phaser works a little differently from the other filters I've used throughout Fluke.

Rather than directly boosting or attenuating certain frequencies, an all-pass filter changes their phase.

I implemented four first-order all-pass filters in series, with each filter passing its output into the next.

Once the signal has passed through all four stages, I mix it back together with the original guitar signal. The difference in phase
between the two signals causes cancellation at certain frequencies, creating notches in the frequency response.

</div>
<div class="phaser-image" markdown="1">

![MXR Phase 90]({{ '/assets/images/realphase.jpeg' | relative_url }})

*The inspiration behind Fluke's phaser.*

</div>
</div>

## Creating the Sweep

The next part was figuring out how to move these notches around to create that sweeping sound.

To do this, I implemented a Low Frequency Oscillator (LFO) using a cosine function. The oscillator is used to continuously recalculate
the coefficient of the all-pass filters as each audio sample is processed.

I settled on a frequency range of 250 Hz to 1800 Hz at standard audio sample rates, with the sweep moving logarithmically between those
two frequencies.

The speed of the oscillator is controlled by the Speed knob on the pedal.

## Implementation

One thing I wanted to avoid was introducing additional latency into the plugin. I had considered using a delay line for modulation
effects, but the all-pass filters gave me a way to achieve the sound I was looking for without needing one.

Each filter only needs to retain a small amount of information from its previous calculation. I store these values separately for each 
of the four stages and for each audio channel.

This also allowed me to implement the phaser directly within the audio processing callback without having to allocate any additional
memory as the guitar is being played.

## Controls

Although the original Phase 90 is known for its simplicity, I wanted a little more control over the effect.

I ended up giving the pedal three controls.

- Speed controls how quickly the oscillator moves through its cycle.
- Blend controls how much of the phaser effect is mixed into the original signal.
- Level controls the output level of the pedal.

All three controls use JUCE's parameter smoothing, transitioning between values over 20 milliseconds. I also applied this to the pedal's on and off switch to avoid an abrupt change in the signal when engaging or disengaging the effect.

The pedal sits before the preamp stages of Fluke, much like where I would normally place a phaser in front of an actual guitar amplifier.

## References



- [Audient - A Beginner's Guide to Modulation](https://audient.com/tutorial/a-beginners-guide-to-modulation/)
- [Sound On Sound - How Phasers Work](https://www.soundonsound.com/sound-advice/how-phasers-work)
- [Fox Music Production - Understanding the Phaser Effect](https://foxmusicproduction.com/phaser-audio-modulation-effect/)
- [MusicDSP - Phaser Code in C++](https://www.musicdsp.org/en/latest/Effects/78-phaser-code.html)
- [JUCE SmoothedValue Documentation](https://docs.juce.com/master/classjuce_1_1SmoothedValue.html)
