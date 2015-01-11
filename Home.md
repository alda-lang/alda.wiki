Nothing to see here, move along.

# Ideas

## Command line syntax

Play a file:
 
    ygg demo.yg
 
Save/export the audio output as a .wav file:
 
    ygg demo.yg file.wav

Optionally choose only a certain part of your score to be played / exported, by using -s (start) and -e (end) markers. These markers can be minute/second marks or custom markers defined in the score. Whenever -s and -e are not specified at the command line, default to the very beginning and the very end of the score.
 
    ygg -s 0:30 demo.yg  <-- plays the score starting at 30 seconds in
    ygg -e 1:00 demo.yg <-- plays the score from the beginning and stops at 1 minute in
    ygg -s 0:30 -e 1:00 demo.yg <-- plays the score just from 0:30 - 1:00
 
    ygg -s chorus demo.yg   <--- plays the score starting from custom marker "chorus" as defined in the score
    ygg -e chorus demo.yg  <--- plays the score up until the "chorus" marker, then stops
    ygg -s chorus -e bridge demo.yg   <--- plays the score starting at the "chorus" marker and ending at the "bridge" marker

## Syntax needs work

- Ties/slurs

## Syntax working, needs implementation

- durations
- pitches/octaves
- notes/rests
- chords
- markers
- attributes

## To do

- advanced rhythm (tuplets/"cram", seconds/milliseconds)
- alternate syntax for changing attributes over time (ex. cresc/decresc with time parameters, instead of having to change the volume manually in steps)
- repeats ( example ) x4
- variables
- drums / percussion
- instrument specific commands/modes (guitar, winds, etc.) 
- waveform synthesis
- a "sampler" instrument
- harness the power of randomness
- modular scores, scores referring to (or consisting of) other scores