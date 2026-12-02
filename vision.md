---
layout: page
title: Vision
permalink: /vision/
---

Vision is a tool I built into Fluke that allows you to see what is happening to the audio signal as you play.
There are currently two ways to view the signal, a frequency spectrum analyzer and an oscilloscope.

I thought this would be a useful feature to have, especially when adjusting the EQ, experimenting with different amounts of gain or 
just trying to understand what the amplifier is doing to the signal.

<div class="vision-section" markdown="1">
<div markdown="1">

## Frequency Spectrum

The spectrum analyzer uses a Fast Fourier Transform (FFT) to convert audio samples from the time domain into the frequency domain.
This allows us to see which frequencies are present in the signal and their relative magnitudes.

Before performing the FFT, I apply a Hann window to the audio samples. This helps reduce spectral leakage, which can occur when analyzing
a finite section of an audio signal. JUCE already provides the tools to perform both of these operations.

## Drawing the Spectrum

Getting the FFT working was one thing, but figuring out how to display the results was another. I had to do some research into how 
frequency bins are calculated and how to map those frequencies to a line on the screen.

The human hearing range is generally considered to be 20 Hz to 20 kHz. For Vision, I chose to display a range of 30 Hz to 16 kHz. This is
a fine range for guitar.

If I were to draw these frequencies on a linear scale, most of the lower frequencies would be squeezed into a very small portion of the 
display. This wouldn't be particularly useful for a guitar amplifier. Instead, I used a logarithmic scale to give the lower frequencies
more room.

Each FFT bin represents a frequency that can be calculated using the sample rate and the size of the FFT.

The magnitude of each bin is converted into decibels, which determines how high or low that point is drawn on the screen. Its frequency
determines where it is placed horizontally.

Once these coordinates are calculated, I connect the points using a JUCE Path. This is what creates the line you see moving across the
frequency spectrum as you play.

</div>
<div class="vision-images" markdown="1">

![Spectrum analyzer]({{ '/assets/images/vision/spectrum.png' | relative_url }})

*Vision in Spectrum mode.*

</div>
</div>

<div class="vision-section" markdown="1">
<div markdown="1">

## Oscilloscope

The oscilloscope takes a slightly different approach. Instead of breaking the signal down into its frequency components, 
it displays the actual shape of the waveform over time.

This was a feature I wanted to include because it gives us a different perspective of what is happening to the signal, 
especially when introducing distortion and clipping.

The implementation involves taking a small section of audio samples and mapping them to coordinates on the screen.
The horizontal position represents time and the vertical position represents the amplitude of each sample.

One thing I had to look into was how oscilloscopes keep a waveform relatively stable on the screen. If we simply start drawing from the
beginning of every new buffer, the waveform can jump around quite a bit.

To help with this, I search through the samples for a point where the signal crosses from a negative value to a positive value.
If one is found, I use that as the starting point when drawing the waveform. This is known as zero crossing triggering.

The oscilloscope is designed to display approximately 25 milliseconds of audio at a time, depending on the sample rate and the
number of available samples.

</div>
<div class="vision-images" markdown="1">

![Oscilloscope waveform]({{ '/assets/images/vision/scope1.png' | relative_url }})

*Vision in Scope mode.*

![More complex waveform]({{ '/assets/images/vision/scope2.png' | relative_url }})

*A more subtle waveform.*


</div>
</div>

## Performance

Since Vision is only there to display information, I wanted to keep as much of its work outside of the audio processing callback as
possible.

The plugin editor uses a timer that requests new audio data 30 times per second. The FFT calculations and the drawing of the spectrum 
and waveform are handled by the editor rather than the audio processing thread.

Vision can also be turned off entirely when it isn't being used. This stops the timer and disables the collection of audio samples 
for the display.

What I enjoyed about building Vision was that it wasn't just another piece of DSP. I had to figure out how to take all that math and
turn it into something I could actually look at and make sense of while playing guitar.

## References

This part of the plugin took a bit more research than some of the others and was pretty tedious at times. Getting the math to work
wasn't necessarily the hardest part, it was figuring out how to actually draw it all on the screen.
Here are a few resources that explain some of the concepts behind Vision.

- [JUCE Spectrum Analyzer Tutorial](https://juce.com/tutorials/tutorial_spectrum_analyser/)
- [JUCE FFT Documentation](https://docs.juce.com/master/classjuce_1_1dsp_1_1FFT.html)
- [FFT Frequency Bin Calculations](https://docs.scipy.org/doc/scipy/reference/generated/scipy.fft.fftfreq.html)
- [Tektronix Oscilloscope Systems and Controls](https://www.tek.com/en/documents/primer/oscilloscope-systems-and-controls)

