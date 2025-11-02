Task 2 – Dual-Port Sine and Cosine Generator
Objective

To extend the sine generator from Task 1 so that it can produce two sine-like waveforms of the same frequency but with a controllable phase difference.
This demonstrates how digital hardware can represent and manipulate phase using memory addressing.

Principle

A sine and cosine are the same waveform shifted in phase by 90 degrees.
In digital terms, a phase shift is achieved by reading the same lookup table from a different starting address

Changing the offset between two addresses therefore changes their relative phase.

Design Description

The circuit uses three familiar blocks:

Counter – produces a steadily increasing address, just like in Task 1.

Dual-port ROM – one memory that can output two data values at once, each for a different address.

Phase offset control – the second address equals the counter address plus an offset value that is varied with the rotary encoder on Vbuddy.

Both ROM outputs represent samples of the same sine table, but one begins later in the sequence, giving a shifted waveform.

At every clock tick:

The counter advances by the increment value (incr), setting the waveform frequency.

Two addresses are read: one from the counter, the other from the counter + offset.

The ROM outputs two 8-bit amplitudes that together form a sine–cosine pair.

Experimental Procedure

Started from the working sine generator of Task 1.

Replaced the single-port ROM with a dual-port version.

Connected one address directly to the counter output and created a second address that adds a phase offset.

Displayed both signals on Vbuddy while adjusting the encoder to vary offset continuously.

Observations

With zero offset, both signals overlapped perfectly.

As the encoder turned, the second waveform slid smoothly relative to the first without distortion.

Offset = 64 produced a clear quarter-cycle lead, corresponding to a cosine waveform.

Increasing the increment value increased frequency for both outputs equally.

When the offset exceeded 255, the waveform wrapped correctly because of modular addressing.

Analysis

The dual-port design allows two simultaneous reads from the same ROM, so both channels stay synchronised in time.
Each waveform completes a cycle every 256 / incr clock cycles, so both share identical frequency.
The only difference is phase, controlled numerically through the address offset.

This approach is used in many signal-processing systems:

Generating I/Q (in-phase and quadrature) signals in modulators.

Creating adjustable phase references in control loops and synthesizers.

Producing stereo or multi-channel waveforms without duplicating hardware.

Difficulties and Fixes

Initially both outputs were identical because the offset term was missing.
Adding the offset restored the phase shift.

Address overflow occasionally produced discontinuities; confining addition to 8 bits fixed the wrap-around.

Plots were confusing when both traces shared colour; separating them visually clarified results.

Conclusion

Task 2 successfully generated two sinusoidal signals of equal frequency and variable phase difference.
The experiment confirmed that phase shifting in digital systems is achieved by address manipulation, not by changing timing.
This is a direct hardware realisation of the mathematical relationship between sine and cosine.