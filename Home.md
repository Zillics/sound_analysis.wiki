# Instrument sound modeling and resynthesis
## Goal
The goal is to find a new way to model single notes of an instrument.
## Methods
### ADSR
To make it simple, we make the assumption that a note consists of three or two parts depending on the type of note: Attack and/or Sustain and Release. This is like the conventional definition of ADSR envelope (https://en.wikipedia.org/wiki/Envelope_(music)), but with a twist.
A guitar string plucked for example consists of only Attack and Release, while a trumpet note consists of Attack,Sustain,Release.
The problem of modeling a note is divided into modeling Attack,Sustain and Release separately.
In order to do that efficiently the first step was to create a function for automatically recognizing the regions for these 3 parts given the soundwave of one note.
This was implemented in the function get_adsr. The function was tested on a number of single note samples from a range of different instruments. On these test samples it performed well enough as a prototype.
Here are some examples of using the function (utilizing its plotting function):
![Banjo](https://github.com/Zillics/sound_analysis/blob/master/Documentation/adsr_banjo.png)
![Trumpet](https://github.com/Zillics/sound_analysis/blob/master/Documentation/adsr_trumpet.png)
![Violin](https://github.com/Zillics/sound_analysis/blob/master/Documentation/adsr_violin.png)
The algorithm is quite simplistic, but it seems robust enough for different instrument types for my prototype application. It analyses the gradient mean amplitude for all harmonic frequencies from the spectrogram and makes decisions of where the start points for sustain and release are based on the maximum and minimum points of this curve as well as rolling variance. For a full understanding of how it works, feel free to look into the get_adsr function.
### ARIMA modeling for amplitude over time on each harmonic frequency (TODO)