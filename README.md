<p align="center">
  <img src="vst/nimbus_logo_custom.svg" width="150" alt="Nimbus particle-cloud emblem">
</p>

# NIMBUS / GreyCloud

**Turn notes into clouds. Let space become an instrument.**

Nimbus is a stereo granular reverb and experimental spatial processor that combines overlapping grains, reverse playback, diffusion and a modulated Feedback Delay Network (FDN). It moves from intimate, almost invisible ambience to vast moving spaces, suspended harmonics and frozen soundscapes.

GreyCloud is the development repository; Nimbus is the musical instrument and plugin; **CloudGreyVerb** is the portable C++17 DSP engine behind them.

[![Plugin and DSP validation](https://github.com/ovelhaaa/GreyCloud/actions/workflows/build-vst.yml/badge.svg)](https://github.com/ovelhaaa/GreyCloud/actions/workflows/build-vst.yml)
[![Web demo](https://github.com/ovelhaaa/GreyCloud/actions/workflows/deploy-pages.yml/badge.svg)](https://github.com/ovelhaaa/GreyCloud/actions/workflows/deploy-pages.yml)
![C++17](https://img.shields.io/badge/C%2B%2B-17-555555)
![JUCE](https://img.shields.io/badge/JUCE-8-e87524)
![WebAssembly](https://img.shields.io/badge/audio-WebAssembly-654ff0)

**[Play Nimbus in your browser](https://ovelhaaa.github.io/GreyCloud/web_wasm/live.html)** ·
[Offline renderer](https://ovelhaaa.github.io/GreyCloud/web_wasm/index.html) ·
[Plugin builds](https://github.com/ovelhaaa/GreyCloud/actions/workflows/build-vst.yml) ·
[Core documentation](src/docs/CLOUD_GREY_VERB_CORE.md)

> **Development status:** functional DSP and plugin beta. Native plugin, live/offline WebAssembly and embedded-oriented core profiles are implemented. Further listening, DAW compatibility and physical microcontroller qualification remain necessary. No production-ready pedal firmware or installer is claimed.

---

## A reverb that can become a sound source

Nimbus is designed for guitar, bass, synthesizers and recorded audio. Instead of treating reverb as a static tail, it makes grain motion, feedback and spectral evolution part of the musical vocabulary.

| Musical territory | What shapes the sound |
| --- | --- |
| **Intimate ambience** | Early energy, all-pass diffusion, stereo width and restrained feedback give a sense of space without obscuring the dry attack. |
| **Granular clouds** | Overlapping stereo grains, Texture, Grain Scan and jitter transform the source into a moving wash. |
| **Reverse bloom** | Continuous forward/reverse mixing brings backward textures into the diffuse tail. |
| **Frozen soundscapes** | Smooth Freeze and Hard Freeze capture sustained material for playing over pads and drones. |
| **Harmonic shimmer** | Selectable pitch ratios: -1 octave, +5th, +1 octave, +1 octave + 5th and +2 octaves. |
| **Deep evolving spaces** | A modulated Hadamard feedback network, low cut, damping and tone tilt shape long, decorrelated tails. |

Ducking, input/output gain, parameter smoothing and feedback protection help keep the dry instrument present while the wet field evolves.

## Try it now — no plugin installation

**[Open Nimbus Live](https://ovelhaaa.github.io/GreyCloud/web_wasm/live.html)**

1. Start the audio engine and load a local audio file.
2. Choose AlwaysOnSubtle, BrightCloud or GreyholeDelayVerb.
3. Explore Mix, Size, Feedback and Texture, then try Reverse and Grain Scan.
4. Hold or latch Freeze to capture a texture; reset the tail to start again.

The live interface processes audio through the actual C++ DSP compiled to WebAssembly in an AudioWorklet. It supports file playback, microphone/instrument input, visual telemetry, local user presets, JSON import/export, Web MIDI mapping and WAV rendering.

The separate [offline renderer](https://ovelhaaa.github.io/GreyCloud/web_wasm/index.html) processes complete files and provides a reproducible Freeze demonstration. Use headphones with live input to avoid acoustic feedback. Browser capture, AudioWorklet and MIDI support depend on the browser, secure context and permissions.

[AudioWorklet guide](web_wasm/AUDIOWORKLET.md) · [Offline WASM guide](web_wasm/README_WASM.md)

## Ten starting points for sound design

| Factory preset | Character |
| --- | --- |
| AlwaysOnSubtle | Quiet, attached depth |
| SmallCloudRoom | Compact, intimate cloud room |
| BassAmbientWash | Warm, spacious bass-friendly ambience |
| BrightCloud | Luminous, airy texture |
| GreyholeDelayVerb | Expansive, moving delay/reverb |
| DarkLongCloud | Deep cinematic decay |
| ShimmerCloud | Harmonic trails |
| FrozenOrganPad | Sustained, playable ambience |
| GlitchSmear | Deliberately fragmented granular texture |
| ReverseSmear | Backward bloom into diffuse space |

The [factory voicing report](src/docs/MILESTONE_3_VOICING.md) and [musical retuning study](src/docs/MILESTONE_3_2_MUSICAL_RETUNING.md) document the intent and measured behavior of these presets. The catalogue includes ReverseSmear in the desktop plugin and core tests; exposed controls and preset availability can differ by host/profile.

## Nimbus — native plugin

The JUCE 8 plugin wraps the shared engine as **VST3, AU and Standalone** targets (AU on macOS). Its implementation includes:

- Host parameter automation and persistent APVTS state.
- Ten factory programs, Edited-state tracking and JSON import/export.
- Host-tempo synchronization for Size and Pre-Delay.
- Normal and 2× oversampled HQ processing, with fixed reported latency across HQ changes.
- Wet fade-out / reset / fade-in on preset and HQ transitions, keeping the dry reference continuous.
- Dedicated performance controls for Freeze, Hard Freeze, Texture, Reverse and Grain Scan.

The transition design intentionally resets incompatible wet history instead of claiming seamless tail preservation across engine changes. See [realtime transition policy](src/docs/MILESTONE_4_REALTIME_TRANSITIONS.md) and [product UX / parameter contract](src/docs/MILESTONE_5_PRODUCT_UX.md).

[Existing interface design mockup](src/assets/images/vst_interface_mockup_1782095388794.jpg) — design reference, not a verified screenshot of the current plugin.

## Engineering the cloud

### One DSP core, multiple hosts

```mermaid
flowchart TB
    CORE["CloudGreyVerb · C++17"]
    CORE --> DESK["Desktop Studio profile"]
    CORE --> WEB["H5 Balanced + shimmer"]
    CORE --> MCU["STM32H5 / H7 profiles"]
    DESK --> JUCE["JUCE · VST3 / AU / Standalone"]
    WEB --> WASM["WebAssembly"]
    WASM --> LIVE["Live AudioWorklet"]
    WASM --> OFF["Offline renderer"]
    MCU -.-> BOARD["Future board integration / I2S DMA"]
```

The core uses 32-bit floating-point processing and host-provided persistent memory. It does not allocate during sample or block processing. Audio I/O, DMA, thread synchronization and host integration remain responsibilities of the application.

The React code catalogue at the repository root is a separate source/documentation viewer, not the audio engine.

### Conceptual signal flow

```mermaid
flowchart LR
    IN["Stereo input"] --> PRE["Pre-delay"]
    PRE --> GRAIN["Granular memory<br/>Forward / reverse"]
    GRAIN --> DIFF["All-pass diffusion"]
    DIFF --> FDN["Modulated Hadamard FDN"]
    FDN --> DEC["Stereo wet field"]
    DEC --> MIX["Dry / wet"]
    IN --> MIX
    FDN --> FB["Damping / weak saturation<br/>Spectral feedback guard"]
    FB --> FDN
    MIX --> OUT["Stereo output"]
```

*Conceptual representation of the main late-field path; the implementation also contains an early-energy path, shimmer, ducking and profile-dependent routing.*

The default balanced topology uses four independently modulated delay lines, a normalized 4×4 Hadamard matrix and an all-pass in each feedback line. Multiphase modulation and independent band-limited stochastic drift aim to create organic motion with less obvious periodic chorusing.

Weak monotonic saturation and a multiband Spectral Feedback Guard provide complementary feedback containment. The guard is designed to preserve normal decays while controlling sustained spectral buildup in extreme settings.

[Core implementation](src/dsp/cloud_grey_verb.cpp) · [Spectral Guard validation](src/docs/SPECTRAL_GUARD_AB_VALIDATION.md) · [Stochastic modulation study](src/docs/STOCHASTIC_FDN_MODULATION_VALIDATION.md)

## Designed to scale

The same source supports four compile-time configurations:

| Profile | Grains | Diffusers | FDN | Loop all-pass / line | Shimmer default |
| --- | ---: | ---: | --- | ---: | --- |
| H5 Low CPU | 3 | 2 | 2×2 | 0 | Off |
| H5 Balanced | 4 | 4 | 4×4 | 1 | Off |
| H7 High Quality | 4 | 4 | 4×4 | 1 | On |
| Desktop Studio | 6 | 4 | 4×4 | 1 | On |

Select one of `CLOUD_GREY_PROFILE_H5_LOW_CPU`, `CLOUD_GREY_PROFILE_H5_BALANCED`, `CLOUD_GREY_PROFILE_H7_HIGH_QUALITY` or `CLOUD_GREY_PROFILE_DESKTOP_STUDIO`. Without an explicit macro the balanced profile is selected. Both WASM builds select Balanced with shimmer explicitly enabled; the plugin uses Desktop Studio.

Embedded-oriented profiles are **not** evidence of physical MCU realtime performance. In particular, delay and pre-delay capacity can require substantially more memory than a basic STM32 board provides. Query the exact float count from `CloudGreyVerb::requiredMemoryFloats(sampleRate)` for the selected profile and sample rate before choosing a memory architecture. The later safety report records a Desktop Studio pool of 1,517,637 floats (about 5.79 MiB) at 48 kHz for one core; HQ and host buffers add further requirements.

[STM32 integration guidance](src/docs/STM32H5_MIGRATION.md) · [Profile and tempo capacity](src/docs/MILESTONE_4_REALTIME_TRANSITIONS.md)

No board-specific STM32 firmware, codec BSP, physical CPU benchmark or DMA qualification is included. The memory API and current source take precedence over older illustrative allocation examples in the documentation.

## Measured, not just described

Nimbus's development uses reproducible impulse responses, musical render comparisons, numerical stress tests and investigations of DSP edge cases.

| Documented experiment | Reported evidence |
| --- | --- |
| **Factory voicing** | Ten presets × ten musical sources in a before/after tuning study; measured decay, gain and mono compatibility. [M3.2](src/docs/MILESTONE_3_2_MUSICAL_RETUNING.md) |
| **FDN modulation** | Maximum measured inter-line modulation correlation reduced from 1.000 to ≤ 0.196; peak excursion from approximately 12.8 ms to 2.8 ms at maximum modulation depth. Reported RT60 change stayed within 2.4%. [Study](src/docs/STOCHASTIC_FDN_MODULATION_VALIDATION.md) |
| **Spectral feedback** | Unity guard gains during the tested normal impulse decays; selective mid-band containment during sustained Freeze. [A/B/C study](src/docs/SPECTRAL_GUARD_AB_VALIDATION.md) |
| **Granular continuity** | Four profiles tested across scan, reverse, texture and sample-rate combinations; sample vs block processing bit-exact in the covered cases. [Report](docs/granular-continuity/README.md) |
| **DSP safety** | 15/15 CTest passes in the documented M6 run; twenty 60-second stress-tail combinations without invalid reads or isolated peaks under the defined test thresholds. [Audit](docs/dsp-safety/README.md) |
| **Realtime memory discipline** | Zero C++ allocations in the documented block-processing and parameter-change test. [Evidence](docs/dsp-safety/circular-ctest.txt) |

These observations belong to the revisions, stimuli and configurations in the linked reports, not a new test of the current HEAD. Automated metrics and host benchmarks do not establish subjective listening preference, DAW compatibility or physical embedded deadlines. The M6 report also records local toolchain blockers for JUCE and sanitizer runs; CI has separate Windows and Linux validation jobs.

### Explore the reverb's impulse response

The FDN analyzer compares 2×2 and 4×4 configurations under the same H5 Balanced setup and generates WAVs, per-preset reports and CSV measurements:

```bash
python src/dsp/run_fdn_ir_analysis.py
```

The default experiment uses 48 kHz, eight seconds per preset and a common external-buffer setting. Outputs appear in `build/fdn-ir/`, including `comparison.md`, `comparison.csv`, and individual renders under `fdn2/` and `fdn4/`. Use `--help` to select the preset, sample rate, duration or memory configuration.

Metrics include broadband and band-specific decay, stereo correlation, mid/side energy, C80, early density, peak and guard activity.

## Build and experiment

```bash
git clone https://github.com/ovelhaaa/GreyCloud.git
cd GreyCloud
```

### 1. Native DSP tests

Requires CMake 3.20+ and a C++17 compiler.

```bash
cmake -S src/dsp -B build/dsp -DCMAKE_BUILD_TYPE=Release
cmake --build build/dsp --parallel 4
ctest --test-dir build/dsp --output-on-failure --parallel 2
```

On Windows, with g++ available, the existing `src/dsp/run_all_profiles.bat` provides an additional profile test runner. See the [DSP safety report](docs/dsp-safety/README.md) for sanitizer commands and before/after reproducibility tooling.

### 2. Nimbus plugin

CMake fetches JUCE 8.0.0 during first configuration. Use a supported C++17 toolchain and platform-specific JUCE dependencies.

```bash
cmake -S vst -B vst/build -DCMAKE_BUILD_TYPE=Release
cmake --build vst/build --config Release --parallel 4
ctest --test-dir vst/build -C Release --output-on-failure
```

Build outputs are under `vst/build/NimbusReverbPlugin_artefacts/Release/` for the Release configuration. The [Build VST Plugins workflow](https://github.com/ovelhaaa/GreyCloud/actions/workflows/build-vst.yml) builds Windows VST3/Standalone and publishes artifacts from successful runs. AU is configured for macOS but not established by that Windows workflow. No versioned installer is currently provided.

### 3. WebAssembly

Activate the Emscripten SDK so `emcc` and `em++` are on PATH, then run:

```bash
cd web_wasm
bash build.sh
bash build_live.sh
python -m http.server 8080
```

Open `http://localhost:8080/index.html` for offline rendering or `http://localhost:8080/live.html` for AudioWorklet processing.

Both builds embed their WASM payload using `SINGLE_FILE=1`. The generated JavaScript modules are build outputs rather than committed source. GitHub Pages rebuilds them through its deployment workflow.

### 4. Integrate the portable engine

Allocate the persistent buffer during initialization, not during the audio callback. Use the exact required size for the compiled profile. A minimal desktop-side integration pattern:

```cpp
#include "cloud_grey_verb.hpp"
#include <vector>

constexpr float sampleRate = 48000.0f;
CloudGreyVerb reverb;
std::vector<float> memory;

void prepare() {
    memory.resize(CloudGreyVerb::requiredMemoryFloats(sampleRate));
    reverb.init(sampleRate, memory.data(), memory.size());
    reverb.setParams(
        CloudGreyVerb::getPreset(CloudGreyVerb::Preset::BassAmbientWash));
}

void process(float* left, float* right, size_t frames) {
    reverb.processBlock(left, right, frames);
}
```

The memory must remain valid throughout processing. On embedded platforms, use appropriately placed preallocated storage rather than allocating in a realtime task. The host is responsible for synchronization, audio conversion and admission of safe runtime parameter changes.

## Repository map

| Location | Purpose |
| --- | --- |
| [src/dsp](src/dsp) | Portable engine, profile tests, IR and benchmark tools |
| [vst](vst) | JUCE processor, plugin UI and host regression tests |
| [web_wasm](web_wasm) | Live/offline WASM hosts and Emscripten wrapper |
| [src/docs](src/docs) | DSP architecture, tuning and integration notes |
| [docs/dsp-safety](docs/dsp-safety) | Reproduced safety defect, corrections and evidence |
| [docs/granular-continuity](docs/granular-continuity) | Granular continuity investigation |
| [tools](tools) | Reproducible comparison tooling |
| [src](src) | React code/documentation catalogue |

The code catalogue can be run with `npm install` and `npm run dev` from the root; it does not require an AI API key. Other scripts include `npm run lint`, `npm run build` and `npm run preview`.

## Direction

Further musical audition, host/DAW compatibility checks, refinement of the plugin and web workflow, and realistic memory/CPU qualification on embedded hardware are the next steps. Portability and acoustic character are developed together, rather than assuming a desktop algorithm will fit a microcontroller unchanged.

---

**Nimbus / GreyCloud** is an independent audio DSP project by [Alexandre Lunelli da Silva](https://github.com/ovelhaaa), Brazil.

Built for musicians who enjoy exploring the space between reverb, delay and texture synthesis. Technical discussion, feedback and collaboration are welcome through [GitHub Issues](https://github.com/ovelhaaa/GreyCloud/issues).
