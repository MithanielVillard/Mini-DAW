## Mini-Daw

This project is a C++ Mini Digital Audio Workstation (DAW), accompanied by a complete graphical editing interface. It enables real-time mixing, DSP processing, and sound spatialization on the Windows platform.

Built using the `XAudio2` and `X3DAudio` APIs, Mini-Daw is made with a decoupled design in mind.

<p>
  <img width="2561" height="1241" alt="mini-daw" src="https://github.com/user-attachments/assets/9e2fd26b-d514-48af-9154-b7c9650397f0" />
</p>

> [!TIP]
> You can download Mini-Daw from the release section next to this page.

## Technical Architecture

- **Asynchronous Audio Streaming**: This architecture utilizes a pure streaming system based on our custom WAV file parser. Audio files are decoded and read on-the-fly from the disk, ensuring low memory usage, regardless of track size or duration.
- **Audio Engine and UI Decoupled system**. Allow easy swap of either the audio engine or the GUI library without having to redo the whole project.
- **Real-Time Processing (DSP)**: The entire audio pipeline (playback, mixing, effect application) is calculated in real-time.
- An **extendable effect system** that behave a bit like VST with their own window.

- Libraries used :
    - **Audio Backend**: Microsoft `XAudio2` & `X3DAudio`
    - **Interface**: Dear `ImGui` (Docking Branch)
    - **Timeline**: `Sequentity` (Heavily Modified)

## Key Features

### Mixing and Routing
- Multiple **channels** with play, pause, and sound editing function
- A **mixer** window with volume, pan and attachable effects

### Effects Chain (DSP)

Mini-Daw embeds some built-in audio effect:

  - **Spatializer**: 3D sound spatialization using X3DAudio to simulate source position, distance, and orientation.

  - **Delay**: Echo effect with feedback control, dry/wet mix, and a circular buffer algorithm.

  - **Tremolo**: Cyclic amplitude modulation with variable waveforms (Sine, Square, etc.) based on interpolation curves (Tweens).

  - **Panomatic**: Auto-panner for automated spatial movement.

  - **MiniEQ**: Audio frequencies vizualiser. No filtering capabilities yet.

  - **VolumeMeter**: Real-time output level analysis and display (dB).
    
  -  **Master Visualizer**: Graphical rendering of the audio signal synchronized with playback for debugging and frequency analysis.

## Building from sources

Mini-Daw uses the [CMake](https://cmake.org/) project generator. Make sure it is installed before compiling the project.

Clone or download the project repository.
Then, inside the Mini-Daw directory : 

```bash
mkdir build && cd build
cmake ..
cmake --build . -j 10
```
## Credits

- Mithaniel Villard-Hernandez (Dev)
- Ethan Gilotin (Dev)
- Noa Pascal (Dev)
