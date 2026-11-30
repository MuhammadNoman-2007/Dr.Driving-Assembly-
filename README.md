# 🏎️ Dr. Driving Lite — 8088 Assembly Edition

A feature-rich retro arcade driving and parking simulation built entirely in **16-bit x86 (Intel 8088) Assembly** using NASM for MS-DOS (`VGA Mode 13h`, `320×200`, 256 colors). Developed as a Computer Organization & Assembly Language (COAL) final project (\~6,880 lines of pure assembly).

## ✨ Features

* **Two Game Modes:**

  * **Highway Mode:** Race 1,000 meters through multi-lane traffic against the clock and fuel gauge. Perform high-speed **Near Misses** to build up a **5× combo multiplier**, and use your turn signals properly to avoid traffic penalties.

  * **Parking Test:** Navigate tight obstacles using a functional ultrasonic **parking sensor** (visual LED bar + proximity audio beeps) and park inside the designated bay.

* **Realistic PRND Transmission:** Full `P` (Park), `R` (Reverse), `N` (Neutral), and `D` (Drive) gear shifting with safety locks (you must come to a complete stop before shifting into Park or switching directions).

* **Garage & Upgrade System:** Earn points to unlock **5 distinct cars** (each with unique top speed, acceleration, grip, and body shapes) and upgrade **Engine**, **Tyres**, and **Brakes** up to Level 3.

* **Dynamic Day/Night & Weather:**

  * Smooth real-time transitions from daylight to deep night with twinkling stars and lit building windows.

  * Toggleable **Headlights** that dynamically illuminate the road ahead.

  * Toggleable **Rain** with overcast skies, slanted rain streaks, and reduced tyre grip/braking physics.

* **Multiple Camera Views:** Switch on the fly between **Cockpit View** (complete with animated steering wheel, speedometer, fuel gauge, and dashboard indicators), **Chase Cam**, and **High Chase Cam**.

* **Custom Engine & Graphics:**

  * VGA Mode 13h (`320×200`, 256 colors) with custom DAC color gradients.

  * Double-buffered rendering (`rep movsw`) with real-time edge smoothing (anti-aliasing) and automatic performance throttling.

* **Multi-layered PC Speaker Sound Engine:** Sound effects, horn, parking sensor beeps, and relay clicks driven via PIT Channel 2.

* **Persistent Progress:** Automatically saves your points, unlocked cars, upgrades, and camera preferences to `DRDRIVE.SAV`.

## 🎮 Controls

### Menu Navigation

| Key | Action | 
| ----- | ----- | 
| **Up / Down** | Navigate menu options | 
| **Enter** | Select highlighted option | 
| **1 / 2 / 3** | Quick-start Highway / Parking / Garage | 
| **Esc** | Quit game | 

### Driving (Highway & Parking)

| Key | Action | 
| ----- | ----- | 
| **P / R / N / D** | Shift gears (Park, Reverse, Neutral, Drive) | 
| **Up** | Accelerate (forward in `D`, backward in `R`) | 
| **Space** or **Down** | Brake | 
| **Left / Right** | Change lanes (Highway) / Steer (Parking) | 
| **Z / X** | Left / Right turn indicator | 
| **H** | Toggle hazard lights | 
| **L** | Toggle headlights | 
| **W** | Toggle rain / clear sky | 
| **C** | Cycle camera views (Cockpit / Chase / High Chase) | 
| **B** | Sound horn | 
| **M** | Mute / Unmute audio (Global) | 
| **Esc** | Pause menu | 

### Garage

| Key | Action | 
| ----- | ----- | 
| **Left / Right** | Browse cars | 
| **Enter** or **Space** | Buy or equip selected car | 
| **1 / 2 / 3** | Upgrade Engine / Tyres / Brakes | 
| **Esc** | Return to Main Menu | 

## 🛠️ Technical Architecture

This project strictly adheres to original **Intel 8088** instruction constraints (`cpu 8086`) and spans \~6,880 lines of NASM assembly:

* **Graphics & Perspective:** Uses a 32-bit fixed-point projection engine (`div`) to render perspective road rows, buildings, and rear-view cars using painter's algorithm sorting.

* **DAC Palette Manipulation:** Instead of redrawing pixels for lighting changes, `relight` modifies the 18-bit VGA DAC color registers (`3C8h`/`3C9h`) directly for day/night transitions, overcast rain dimming, and headlight road illumination.

* **Post-Processing Anti-Aliasing:** Scans the back buffer using `repe cmpsb` to detect high-contrast edges, blends adjacent pixels in 12-bit RGB space, and maps them back to the closest palette index via a pre-computed 4 KB inverse color lookup table (`invmap`).

* **Interrupt-Driven Timing & Input:**

  * **INT 9 (Keyboard ISR):** Custom scan-code handler supporting simultaneous multi-key states (`keys[128]`) alongside single-press edge detection.

  * **INT 8 (Timer ISR):** Reprograms PIT Channel 0 to **60 Hz** for frame-rate independent physics and background audio playback.

* **PC Speaker Audio:** Drives PIT Channel 2 (`42h`/`43h`) and Port `61h` from the timer interrupt using assembly-time note macros (`NOTE freq, ticks`).

## 🚀 Building and Running

### Prerequisites

* **NASM** (Netwide Assembler)

* **DOSBox** or **DOSBox-X** (to emulate a 16-bit MS-DOS environment)

### Clone & Compile

```
git clone https://github.com/MuhammadNoman-2007/Dr.Driving-Assembly-.git
cd Dr.Driving-Assembly-
nasm -f bin Dr.asm -o drdriving.com

```

### Running in DOSBox

1. Mount the repository folder in DOSBox:

   ```
   mount c /path/to/Dr.Driving-Assembly-
   c:
   
   ```

2. Set CPU cycles to maximum (or \~15,000–30,000 cycles for smooth 60 FPS with anti-aliasing enabled):

   ```
   cycles max
   
   ```

3. Run the executable:

   ```
   drdriving.com
   
   ```

## 📁 Project Structure

```
├── Dr.asm          # Final complete 8088 assembly source code (~6,880 lines)
├── phase-1.asm     # Development milestone — Phase 1
├── phase-2.asm     # Development milestone — Phase 2
├── phase3.asm      # Development milestone — Phase 3
├── DRDRIVE.SAV     # Auto-generated binary save file (10 bytes)
└── readme.md       # Project documentation

```

## 👨‍💻 Authors & Collaborators

* **Muhammad Noman** — Creator ([@MuhammadNoman-2007](https://github.com/MuhammadNoman-2007))

* **Muhammad Adeel Azhar** — Creator & Collaborator ([@Muhammad-Adeel-Azhar](https://github.com/Muhammad-Adeel-Azhar))