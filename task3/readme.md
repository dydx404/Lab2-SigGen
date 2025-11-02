Task 3 – Signal Delay Using Dual-Port RAM
Objective

To design a system that captures a live audio signal from the Vbuddy microphone, stores it in memory, and reproduces a delayed version of that same signal.
This experiment demonstrates how real-time signal capture, storage, and playback can be implemented digitally using a dual-port RAM.

Principle

In continuous time, a delay is a system where

𝑦
(
𝑡
)
=
𝑥
(
𝑡
−
𝜏
)
y(t)=x(t−τ)

meaning the output is a shifted version of the input.

In a digital system, we achieve this not by physically waiting but by reading older samples from a memory buffer.
If samples arrive at a fixed rate, storing them sequentially into RAM and reading them back from an earlier address produces a controlled delay.

Two mechanisms make this possible:

A write pointer that always writes the newest sample.

A read pointer that reads a sample from several addresses behind (the delay offset).

As both pointers move forward together, the output continuously trails the input by a constant number of samples.

Design Description

Dual-Port RAM

One port dedicated to writing the microphone input.

The other port dedicated to reading the delayed data.

Size: typically 512 × 8 bits (enough for a moderate delay).

Memory wraps around automatically, forming a circular buffer.

Address Control

The write address increments every clock cycle.

The read address equals write_addr + offset, where offset controls how far back in time we read.

The rotary encoder on Vbuddy provides the offset value in real time.

Signal Flow

The microphone’s digital samples enter the RAM.

The same samples reappear later as they are read from older positions.

Both original and delayed signals are plotted on Vbuddy to visualise the delay.

Experimental Procedure

Constructed a dual-port RAM module with independent read and write ports.

Connected the Vbuddy microphone input to the write data port.

Used a counter to generate the write address; applied modulo wrapping for continuous operation.

Generated the read address by adding an adjustable offset.

Visualised both live and delayed waveforms simultaneously on Vbuddy while varying the delay using the encoder.

Observations

The live waveform responded instantly to sounds from the microphone.

The delayed waveform appeared identical in shape but shifted to the right on the time axis.

Increasing the encoder value increased the horizontal separation between the two signals, confirming a longer delay.

For small offsets, the two waveforms nearly overlapped; for large offsets, the delay approached the limit of the RAM capacity.

When the offset exceeded the memory depth, the wrap-around maintained continuous behaviour without glitches.

Analysis

The design acts as a digital delay line, a core component of many DSP systems.
At each clock, the system performs:

Write: store the newest input sample.

Read: fetch a sample that was written offset cycles earlier.


Because the RAM has two ports, reading and writing occur in the same clock cycle without interference — vital for real-time streaming.

This same structure is used in:

Audio effects (echo, reverb, flanger)

Digital communication systems (FIFO buffering, channel equalisation)

Control loops requiring past sample access.