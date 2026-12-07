# Aegis Voice — Titan V13 Core

The on-device offline speech transcription engine behind **Aegis Offline AI Keyboard**. Built on the architectural foundation of patent **CN 122201305 A** — asynchronous dual-track inference with timestamp-anchored UI replacement.

Everything runs on local silicon. No network is used at any point, for any feature.

## Capabilities

- **Continuous dictation** — up to 200 minutes of real-time transcription without dropping a syllable.
- **Offline Studio (batch)** — import MP3/MP4 files and transcribe up to 500 minutes in a single session.
- **Local lexicon** — a locally stored dictionary of over 1 million English words across four domains: General, Tech, Legal, Business.
- **Compute Dashboard** — reports queue depth and shows exactly how far behind real time the engine is on a given device.
- **Hot-word injection** — user-supplied terms override the decoder graph without touching the acoustic model.

## Platform and requirements

| Item | Requirement |
| --- | --- |
| Chipset | Snapdragon 8 Gen 3 or above |
| Memory | 12 GB LPDDR5X |
| OS | Android 14 or above |
| Language | English |

The chipset floor exists because of NPU throughput, not the operating system. This is a streaming pipeline: audio arrives at the speed of speech, and the engine must at least match that rate. On a flagship NPU it comfortably outruns real time, so the queue is already empty when recording stops and the final text renders within one to two seconds.

On weaker silicon the queue does not drain, it accumulates. A device processing at half of real time will still hold 90 minutes of unprocessed audio after a three-hour recording, and need roughly another three hours to clear it. The engine does not crash and the app does not lose data while it is open — but the transcription stays incomplete if the process is killed before the queue empties.

## Architecture

Strict physical isolation between three layers:

1. **Java/Kotlin UI layer**
2. **C++ compute and cryptography layer**
3. **Encrypted assets**

Fast track (CPU) streams draft text to the screen at millisecond latency. Slow track (NPU) runs the large on-device model in the background. When the slow track finalizes a slice, the replacement engine looks up the draft's screen position by global timestamp and overwrites it in place. Memory stays constant because a slice's inference cache is released only after the next slice's final text reaches the screen.

## The 180 MB encrypted asset package

The ~180 MB package holding the acoustic models and the 1-million-word lexicon is encrypted. The decryption logic is fully visible in the open-sourced C++ layer; if you want to unpack or modify those files, reverse-engineer the mechanism from the source. No further documentation on the encryption scheme is provided here.

If you do not intend to modify the assets, drop the package into the project as instructed — the engine decrypts in memory at runtime.

## Qualcomm QNN NPU setup

This project supports Qualcomm Hexagon DSP/NPU acceleration. The official `.so` binaries cannot be redistributed here because of Qualcomm's licensing terms.

1. Download the Qualcomm Neural Network (QNN) SDK from the Qualcomm Developer Network.
2. Place the required binaries (`libQnnHtp.so`, `libQnnSystem.so`) as shown in the blueprints.

`CMakeLists.txt` carries an auto-detection shield: without those binaries the engine downgrades to CPU/GPU execution and the build still succeeds.

## HarmonyOS counterpart

The same architecture ships on HarmonyOS NEXT as **Fanxing Buyu Input Method** (Huawei AppGallery), tuned for Chinese out-of-vocabulary hot words. It carries no hardware gate: the Mate 60, the lowest device that runs HarmonyOS NEXT, has been tested.

## License

MIT. See `LICENSE`.

Copyright (c) 2026 Lucas Y.C. Wang
