# University Projects

An index of my university coursework projects. Each project lives in its own
repository and is linked here as a **git submodule**, so it stays independently
cloneable and versioned while still being browsable from one place.

## Projects

### [MIPS Sorting Visualizer](https://github.com/AhmedElrefaeyy/MIPS-Sorting-Visualizer)

Bubble Sort implemented in raw MIPS Assembly (run via the MARS simulator),
with a Python/Tkinter GUI that animates every comparison and swap in real time.

<img src="https://raw.githubusercontent.com/AhmedElrefaeyy/MIPS-Sorting-Visualizer/main/docs/screenshot.png" alt="MIPS Sorting Visualizer screenshot" width="640" />

### [Flame and Weather Detection System](https://github.com/AhmedElrefaeyy/Flame-and-Weather-Detection-System)

An Arduino-based environmental monitoring system combining a flame sensor,
MQ2 smoke sensor, DHT11 temperature/humidity sensor, and an LDR light
sensor, with live readings on a 16x2 LCD and audible smoke alerts.

<img src="https://raw.githubusercontent.com/AhmedElrefaeyy/Flame-and-Weather-Detection-System/main/docs/circuit-diagram.png" alt="Flame and Weather Detection wiring diagram" width="640" />

### [AM Receiver Project](https://github.com/AhmedElrefaeyy/AM-Receiver-Project)

A Signal Processing course project: a discrete-component AM radio receiver
that tunes into medium-wave broadcast stations and reproduces the audio
through a speaker.

<img src="https://raw.githubusercontent.com/AhmedElrefaeyy/AM-Receiver-Project/main/docs/circuit-diagram.png" alt="AM Receiver circuit schematic" width="480" />

### [Smart Fan](https://github.com/AhmedElrefaeyy/Smart-Fan)

A Computer Interfacing course project: an Arduino-based fan controller that
sets its speed from the room temperature, stops when nobody is nearby, and
sounds an alarm with the fan at full speed when it detects smoke or gas.

<img src="https://raw.githubusercontent.com/AhmedElrefaeyy/Smart-Fan/main/docs/wiring.png" alt="Smart Fan wiring diagram" width="640" />

## Cloning

Since the projects are submodules, clone with `--recurse-submodules` to pull
their content too:

```bash
git clone --recurse-submodules https://github.com/AhmedElrefaeyy/University-Projects.git
```

If you already cloned without that flag:

```bash
git submodule update --init --recursive
```
