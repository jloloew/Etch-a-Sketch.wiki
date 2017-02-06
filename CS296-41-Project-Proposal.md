# Lena the Etch a Sketch
_by Bliss Chapman (nbchapm2) and Justin Loew (jloew2)._

## Overview
We propose building a robotic picture-drawing etch a sketch that uses edge detection algorithms to process a picture into points.  The points are fed into a traveling salesman algorithm to join them into a continuous line that can be drawn on a physical Etch A Sketch.  We will be using servo motors powered by a Raspberry Pi to choreograph knob twists of an off-the-shelf Etch A Sketch.

## Project Milestones
Although our primary focus for this course will be interfacing the existing codebase with the servo hardware, we expect substantial changes to be made to the underlying algorithms including pursuit of higher parallelization and making better use of system resources (i.e. GPU vs CPU).

### February:
	- existing codebase compiles on Linux 
	- refactor codebase as necessary to abstract away underlying algorithms that may be subject to change
	- testing and iOS visualization infrastructure for algorithmic output
	- research alternative algorithms 
	- read up on servo motor control interface documentation

### March:
	- hardware testing/verification: make trial project that controls servo motors
	- first draft integration of physical Etch A Sketch as an output device for algorithmic codebase

### April:
	- full integration of algorithms, servo motors, Etch A Sketch
	- optimize Etch A Sketch/servo output fidelity to algorithmic results
	- prepare presentation

### Challenges
- Getting C++ codebase to compile on Linux (Raspberry Pi) and macOS (iOS testing/visualization app).
- Hardware breaks for no reason and algorithmic output can be hard to translate into Servo language.
- Finding documentation for pulse width modulation to control servo motors.