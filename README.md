# THE DESTRUCTION OF SYSTEM32

### A Windows Horror Simulation Built with Python

**THE DESTRUCTION OF SYSTEM32** is an audiovisual horror simulation designed to create the illusion of a fictional Windows system failure.

Built with Python and Tkinter, this project combines visual effects, sound effects, voice narration, animated elements, and simulated system errors to create an unsettling Windows-themed experience.

The simulation uses familiar Windows interface elements and visual effects to make the experience feel like something is seriously wrong with the system, while keeping the actual operating system and its files untouched.

> **IMPORTANT: THIS IS A SIMULATION.**
>
> This project does not destroy, modify, rename, or delete System32 or any other Windows system files. All system errors, crashes, and destruction effects are fictional and are presented for entertainment purposes.

---

## Features

- **Animated Character:** An animated character appears as part of the horror experience.
- **Voice Narration:** Optional text-to-speech narration using `pyttsx3`.
- **Windows Sounds:** Uses Windows system sounds to create atmosphere.
- **Visual Glitches:** Simulated graphical glitches and distortion effects.
- **Fake Error Windows:** Fictional error messages and system warnings.
- **Cursor Trail:** A visual effect that follows the cursor's position.
- **System32 Showcase:** Opens File Explorer to display the actual Windows System32 folder.
- **Simulated BSOD:** Displays a fictional Blue Screen of Death as part of the ending.

## Technologies

- Python
- Tkinter
- `winsound`
- `pyttsx3` (optional voice narration)
- `pywinauto` (optional Windows UI automation)

## Requirements

- Windows 10 or Windows 11
- Python 3
- Required Python packages for the selected version

Optional dependencies may be required for certain features.

## Versions

The project contains two different implementations. Each version has its own approach to presenting the horror simulation.

### Version 1 - Initial Implementation

The original implementation of the simulation.

This version focuses on the main audiovisual horror experience, including animation, narration, Windows sounds, visual glitches, fake error windows, cursor effects, and the simulated BSOD.

It also opens File Explorer to display the actual System32 folder without modifying its contents.

This version does not include an elevated Command Prompt sequence or an Administrator permission request.

### Version 2 - Updated Implementation

An updated implementation that introduces an additional fictional command prompt sequence involving Windows User Account Control (UAC).

At the end of the simulation, this version requests Administrator permission through UAC and, if permission is granted, opens an elevated Command Prompt window displaying a fictional system destruction message.

The command prompt sequence is part of the visual presentation and does not actually destroy or modify System32.

## Safety & Disclaimer

This project is intended for educational and entertainment purposes.

- No system files are deleted or modified.
- No registry keys are changed.
- No startup entries, scheduled tasks, or services are created.
- No persistence mechanisms are used.
- No actual system crash is triggered.
- The displayed errors and BSOD are simulated.
- The application can be closed using its intended exit control (`ESC`).

**Use the simulation responsibly.** Its full-screen visual effects may surprise or confuse someone who is not aware that it is running. Do not run it on someone else's computer without their permission.

## Project Status

This project is a fictional Windows horror simulation. Its purpose is to explore Python GUI programming, audiovisual effects, and the recreation of familiar Windows visual elements in a harmless environment.

---

**Created with Python.**  
**A fictional destruction. No real destruction.**
