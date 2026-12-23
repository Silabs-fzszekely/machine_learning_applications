# Sensory Wake Word Detection

This application uses Sensory TrulyHandsFree Micro (THF Micro) 8.5.4 to recognize spoken phrases and control two board LEDs. It uses the existing keyword models bundled under `app/include/model/`.

## Supported boards

| Board | Targets | SDK |
|---|---|---|
| xG24 Dev Kit | BRD2601A, BRD2601B | Simplicity SDK 2026.6.2 |
| xG26 Dev Kit | BRD2608A, BRD2608B | Simplicity SDK 2026.6.2 |

Prebuilt firmware is available in `bin/<board>/sensory_wakeupword_series_2.s37`. The board provides the microphone and two LEDs required by the sample.

## Build and flash

With the Simplicity Installer CLI (`slt`) available, run the commands below from the repository root. The project recipe in `app/pkg.slt` selects Simplicity SDK 2026.6.2 and GNU Arm Embedded 14.2.rel1. The repository's shared CI workflow uses the same recipe for all four boards.

```sh
cd application/voice/sensory_wakeupword/app
slt install
export ARM_GCC_DIR="$(slt where gcc-arm-none-eabi)"
export PATH="$ARM_GCC_DIR/bin:$(slt where slc-cli):$(slt where cmake)/bin:$(slt where ninja):$PATH"
slc generate -p sensory_wakeupword_series_2.slcp --with brd2601b \
  -d target/brd2601b --output-type cmake --toolchain gcc
cd target/brd2601b/cmake_gcc
cmake --workflow --preset project
```

Replace `brd2601b` with `brd2601a`, `brd2608a`, or `brd2608b` as needed. On Windows, use a short generation path if the workspace path exceeds CMake's object path limit.

To flash a prebuilt image, use Simplicity Commander with the matching board. For example, from the repository root:

```sh
commander flash application/voice/sensory_wakeupword/bin/brd2601b/sensory_wakeupword_series_2.s37
```

## Runtime behavior

The default `hello_gecko` model prints each recognized phrase to the board's VCOM UART and changes the LEDs:

| Phrase | LED behavior |
|---|---|
| Hello Gecko | Both LEDs on |
| Bye Bye Gecko | Both LEDs off |
| Gecko Red | Red on, green off |
| Gecko Green | Green on, red off |

All four phrases and LED states were verified on BRD2601B with firmware built using Simplicity SDK 2026.6.2. To use another bundled model (`go_silabs`, `voice_genie`, or `voice_genie_small`), change the model include paths in `app/app.c`.

## Model and runtime

The bundled models were created with Sensory VoiceHub. The existing `hello_gecko` model was retained without retraining or conversion. The application does not require MLTK or the AI/ML SDK extension.

The project links the prebuilt Cortex-M33 THF Micro 8.5.4 library under `app/lib/`. Sensory approved public distribution of `sensorylib.h` and `sensorytypes.h` as supplied in `app/include/`. A clean checkout includes these build inputs and the model. The full vendor SDK is not included.

Silicon Labs source files are governed by the MSLA. Refer to the existing [LICENSE](LICENSE) and applicable Sensory EULA for model and runtime terms. The supplied development package documents limits of 107 recognitions and 11.43 hours.
