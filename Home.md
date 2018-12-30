# Instrument sound modeling and resynthesis
## Goal
The goal is to find a new way to model single notes of an instrument.
## Methods
### ADSR
To make it simple, we make the assumption that a note consists of three or two parts depending on the type of note: Attack and/or Sustain and Release.
A guitar string plucked for example consists of only Attack and Release, while a trumpet note consists of Attack,Sustain,Release.
The problem of modeling a note is divided into modeling Attack,Sustain and Release separately.
In order to do that efficiently the first step was to create a function for automatically recognizing the regions for these 3 parts given the soundwave of one note.
This was implemented in the function get_adsr. The function was tested on a number of single note samples from a range of different instruments. On these test samples it performed well enough as a prototype.
Here are some examples of using the function (utilizing its plotting function):
