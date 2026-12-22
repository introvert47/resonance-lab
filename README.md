# Resonance Lab

A free tone generator that runs in your browser: binaural beats, solfeggio tones, a theremin, background noise and a drone, with a live oscilloscope. One HTML file, no install, no accounts.

**Live:** [resonance-lab-04.vercel.app](https://resonance-lab-04.vercel.app/)

## What it does

- **Presets in four groups:** Study & Focus, Sleep & Deep Rest, Solfeggio Tones and Meditation & Energy. Tapping one loads it and starts playing.
- **Your own sound:** set the carrier tone (20 to 1000 Hz), the waveform (sine, triangle, sawtooth or square) and the binaural beat (0.5 to 40 Hz). A label shows which brainwave band the beat falls in, from delta to gamma.
- **Theremin:** switch it on and drag across the oscilloscope. Left and right change pitch, up and down change brightness. It works with touch without scrolling the page.
- **Layers:** white, pink or brown noise, and a harmonic drone built from the carrier.
- **Sleep timer:** pick 15 to 90 minutes. It counts down while playing and fades out over the last 20 seconds.
- **Remembers you:** your last settings come back when you reopen the page.
- **Keyboard:** press Space to play or stop.

## Use headphones for binaural beats

A binaural beat forms when each ear hears a slightly different frequency. With speakers the two tones mix in the air and the effect is lost. With the beat switched off, the tone plays the same in both ears.

## How it works

The page uses the Web Audio API. Two oscillators feed the left and right channels through a channel merger, and their frequencies sit half the beat above and below the carrier. The signal passes through a low-pass filter, a limiter and an analyser, which drives the oscilloscope. The scope only redraws while sound is playing and the tab is visible, and the audio engine suspends itself a moment after you stop, so it doesn't drain your battery.

## Safety

This is for relaxation and focus. It is not medical treatment, and the healing claims tied to solfeggio frequencies are traditional beliefs without clinical proof. Keep the volume low and stop if anything feels uncomfortable. If you have epilepsy or a hearing condition, talk to a doctor first.

## Built with

HTML, CSS and vanilla JavaScript. Fonts are Manrope and JetBrains Mono from Google Fonts.

Made by [Hamza Nasir](https://dev-portfolio-02.vercel.app/).
