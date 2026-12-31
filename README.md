# Awesome Audio Softwares

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[日本語版はこちら / Japanese](README.ja.md)

A curated list of useful audio software — DAWs, editors, plugin hosts, open-source tools, visualization, and analysis — for musicians, engineers, researchers, and makers. Badges show GitHub stats — ⭐ stars, latest release date (YYYY/MM/DD) and last commit — refreshed daily by [shvyac/b](https://github.com/shvyac/b).

## Contents

- [DAWs](#daws)
- [Audio editors](#audio-editors)
- [Plugin hosts & formats](#plugin-hosts--formats)
- [Effects & processing](#effects--processing)
- [Synthesizers & modular](#synthesizers--modular)
- [Music visualization](#music-visualization)
- [Audio analysis & metering](#audio-analysis--metering)
- [DJ & live](#dj--live)
- [Voice typing & text-to-speech](#voice-typing--text-to-speech)
- [Infrastructure & I/O](#infrastructure--io)
- [Libraries & frameworks](#libraries--frameworks)
- [Related lists](#related-lists)
- [Contributing](#contributing)
- [shvyac's awesome lists](#shvyacs-awesome-lists)

---

## DAWs

Digital audio workstations for multitrack recording, MIDI, mixing, and arranging.

### Open source / free

- [Ardour](https://ardour.org/) - Professional open-source DAW for audio/MIDI recording, mixing, automation, and plugin hosting (LV2, VST2/VST3, AU, LADSPA). Linux, macOS, Windows. The 9.x series (from 9.0, Feb 2026) adds Region FX, piano-roll editing, multi-touch support, and keys & scales; point releases continue through 9.10.
- [SoundCraft](https://getartcraft.com/apps/soundcraft) ![](https://shvyac.github.io/b/storytold/soundcraft.svg) - Open-source (Apache-2.0) DAW written from scratch in pure Rust by the ArtCraft team: multitrack editing, mixer with plugins, sends and automation, MIDI, recording and bouncing. macOS, Windows, Linux, FreeBSD and a WebAssembly build; `soundcraft-cli mcp` lets AI agents drive it. Pre-alpha. ([GitHub](https://github.com/storytold/soundcraft))
- [LMMS](https://lmms.io/) - Open-source DAW focused on electronic music: pattern sequencing, piano roll, built-in synths/effects, VST/SoundFont support. The 1.3 series is in alpha (1.3.0-alpha.2, Sep 2026) on the way to a stable release. ([GitHub](https://github.com/LMMS/lmms) ![](https://shvyac.github.io/b/LMMS/lmms.svg))
- [Qtractor](https://qtractor.sourceforge.io/) - Qt-based Linux DAW for MIDI and audio with JACK-friendly routing.
- [Zrythm](https://www.zrythm.org/) - Modern GPL DAW with timeline editing, automation, and LV2/VST/CLAP plugin support. v2 (C++/Qt rewrite) is in alpha testing as of 2026.
- [Stargate](https://github.com/stargatedaw/stargate) ![](https://shvyac.github.io/b/stargatedaw/stargate.svg) - Lightweight cross-platform DAW with a routing matrix and built-in plugin suite; aims to run well on modest hardware.
- [openDAW](https://opendaw.studio/) - Free, open-source web-based DAW that runs in the browser with no install or sign-up; aimed at music education. AGPL-3.0 with a commercial dual license. ([GitHub](https://github.com/andremichelle/openDAW) ![](https://shvyac.github.io/b/andremichelle/openDAW.svg))
- [Synkopa](https://miskibin.github.io/synkopa/) - Open-source DAW with an FL Studio-style workflow (patterns, Channel Rack, piano roll, mixer, vocal tuning) and a CLI for scripting. Rust engine; Windows, macOS, Linux. AGPL-3.0. ([GitHub](https://github.com/miskibin/synkopa) ![](https://shvyac.github.io/b/miskibin/synkopa.svg))
- [Waveform Free](https://www.tracktion.com/products/waveform-free) - Free edition of Tracktion Waveform (currently Waveform Free 14); full DAW feature set with plugin hosting (registration required).
- [Cakewalk Sonar](https://www.cakewalk.com/sonar) - Full-featured Windows DAW; successor to the now-retired Cakewalk by BandLab (formerly SONAR). Free tier usable without a membership; opens existing `.cwp` projects. Requires Windows 11.

### Commercial (reference)

Widely used commercial DAWs; listed for interoperability and workflow context.

- [REAPER](https://www.reaper.fm/) - Efficient, highly scriptable DAW (Cockos) with broad plugin format support (VST/VST3/AU/CLAP/LV2/JS) and a generous evaluation license. ([cockos.com/reaper](https://www.cockos.com/reaper/))
- [Ableton Live](https://www.ableton.com/live/) - Session/arrangement DAW popular for electronic music and live performance (Live 12).
- [Logic Pro](https://www.apple.com/logic-pro/) - Apple's macOS/iPad DAW with deep stock instruments and mixing tools. Sold as a one-time purchase or as part of the Apple Creator Studio subscription bundle.
- [FL Studio](https://www.image-line.com/fl-studio/) - Pattern- and playlist-oriented DAW (Image-Line) with strong beat-making workflows.
- [Cubase](https://www.steinberg.net/cubase/) - Steinberg's long-running production DAW; origin of the VST ecosystem.
- [Bitwig Studio](https://www.bitwig.com/) - Modular, clip-launcher DAW with The Grid and strong modulation/routing.

---

## Audio editors

Multitrack or destructive editors for recording, cleanup, podcasts, and file work.

- [Audacity](https://www.audacityteam.org/) - Free, open-source multitrack audio editor and recorder; widely used for podcasts, cleanup, and simple editing. VST3/Nyquist plugins. Audacity 4 (Sep 2026; 4.0.2 in Nov 2026 fixes crashes and project corruption, with 4.1 in development) is rebuilt on Qt with non-destructive, overlapping/groupable clips, a redesigned UI, workspaces, and a new `.aup4` project format; MIDI tracks, the Mixer, and Macros are not yet in 4.0, and the 3.7.x line still receives fixes. ([GitHub](https://github.com/audacity/audacity) ![](https://shvyac.github.io/b/audacity/audacity.svg), [Changelog](https://www.audacityteam.org/changelog/))
- [Tenacity](https://tenacityaudio.org/) - Community fork of Audacity focused on libre defaults and plugin formats (VST, LV2, LADSPA, AU). Developed on Codeberg (GitHub is a read-only mirror); 1.3.5 (Jul 2026) adds native ASIO, Windows on ARM, and restored macOS builds. ([Codeberg](https://codeberg.org/tenacityteam/tenacity))
- [Ocenaudio](https://www.ocenaudio.com/) - Free cross-platform audio editor with real-time effects preview, VST support, and a strong spectrogram view.
- [PitchShiftLab](https://pitchshiftlab.com/) - Free browser-local WebAssembly audio pitch (±12 st, -31.77 ct 432 Hz), musical key, and pitch-locked BPM (0.5x–2.0x) tool with A/B loop and local WAV/MP3 export; zero server uploads, no signup.

---

## Plugin hosts & formats

Standalone hosts and the formats plugins ship in.

- [Carla](https://kx.studio/Applications:Carla) - Modular plugin host (KXStudio): LADSPA, DSSI, LV2, VST2/VST3, AU, SF2/SFZ; JACK and native drivers. ([GitHub](https://github.com/falkTX/Carla) ![](https://shvyac.github.io/b/falkTX/Carla.svg))
- [LV2](https://lv2plug.in/) - Open plugin standard widely used on Linux (and elsewhere); successor lineage to LADSPA/DSSI.
- [CLAP](https://cleveraudio.org/) - Modern open plugin API (CLever Audio Plugin) with growing host/plugin support.
- [JUCE](https://juce.com/) - Cross-platform C++ framework used to build many commercial and open-source audio apps and plugins.

---

## Effects & processing

FX suites, listening tools, and processing chains.

- [LSP Plugins](https://lsp-plug.in/) - Large open-source suite of studio processors (EQ, dynamics, metering, spatial, etc.) in LV2/LADSPA/VST/CLAP and standalone forms.
- [EffeTune](https://github.com/Frieve-A/effetune) ![](https://shvyac.github.io/b/Frieve-A/effetune.svg) - Free real-time audio effect processor by Frieve-A for enhancing music listening: 100+ effects (EQ, tube amp, room correction, visualizers, etc.) as a Web/PWA, desktop app, Chrome/Edge extension, and VST3.
- [Airwindows Consolidated](https://www.airwindows.com/consolidated/) - All of Chris Johnson's free, MIT-licensed Airwindows effects in a single plugin (CLAP/VST3/AU/LV2) for macOS, Windows, and Linux.
- [ZL Equalizer](https://zl-audio.github.io/plugins/zlequalizer2/) - Free, open-source (AGPL-3.0) dynamic equalizer plugin (VST3/AU/LV2/AAX) for Windows, macOS, and Linux. ([GitHub](https://github.com/ZL-Audio/ZLEqualizer) ![](https://shvyac.github.io/b/ZL-Audio/ZLEqualizer.svg))
- [Neural Amp Modeler](https://www.neuralampmodeler.com/) - Free, open-source neural-network guitar amp/pedal capture and playback plugin; large community model library. ([GitHub](https://github.com/sdatkinson/NeuralAmpModelerPlugin) ![](https://shvyac.github.io/b/sdatkinson/NeuralAmpModelerPlugin.svg))
- [Ultimate Vocal Remover](https://github.com/Anjok07/ultimatevocalremovergui) ![](https://shvyac.github.io/b/Anjok07/ultimatevocalremovergui.svg) - Open-source GUI for AI stem separation (vocals/instrumental/drums, etc.) using Demucs, MDX-Net, and other models.
- [The Infinite Crate](https://magenta.withgoogle.com/infinite-crate) - Google Magenta's DAW plugin (VST3/AU) for macOS and Windows that brings the Lyria RealTime live music model into the DAW, generating music from text prompts for sampling; open-sourced under Apache-2.0 in Mar 2026. ([GitHub](https://github.com/magenta/the-infinite-crate) ![](https://shvyac.github.io/b/magenta/the-infinite-crate.svg))
- Stock / host FX - Most DAWs above ship useful EQ, dynamics, delay, and reverb; prefer durable host docs when choosing a primary chain.

---

## Synthesizers & modular

Instruments, modular environments, and drum machines.

- [VCV Rack](https://vcvrack.com/) - Virtual Eurorack modular synthesizer; free Rack Free edition plus commercial modules; DAW plugins available.
- [Cardinal](https://cardinal.kx.studio/) - Open-source modular synthesizer / VCV Rack fork as plugin and standalone. ([GitHub](https://github.com/DISTRHO/Cardinal) ![](https://shvyac.github.io/b/DISTRHO/Cardinal.svg))
- [plugdata](https://plugdata.org/) - Pure Data as a plugin (VST3/AU/LV2/CLAP) and standalone app with a modern visual patching GUI. ([GitHub](https://github.com/plugdata-team/plugdata) ![](https://shvyac.github.io/b/plugdata-team/plugdata.svg))
- [Bespoke Synth](https://bespokesynth.com/) - Modular node-based synth/DAW hybrid with complex routing and VST hosting. ([GitHub](https://github.com/BespokeSynth/BespokeSynth) ![](https://shvyac.github.io/b/BespokeSynth/BespokeSynth.svg))
- [Surge XT](https://surge-synthesizer.github.io/) - Open-source hybrid synthesizer (wavetable / FM / etc.) as VST3/AU/LV2/CLAP. ([GitHub](https://github.com/surge-synthesizer/surge) ![](https://shvyac.github.io/b/surge-synthesizer/surge.svg))
- [OB-Xf](https://github.com/surge-synthesizer/OB-Xf) ![](https://shvyac.github.io/b/surge-synthesizer/OB-Xf.svg) - Free, open-source (GPL-3.0) Oberheim OB-X-inspired virtual analog synth from the Surge Synth Team; a modernized continuation of OB-Xd. Stable 1.0 released in 2026 for macOS, Windows, and Linux.
- [Dexed](https://asb2m10.github.io/dexed/) - Open-source (GPL-3.0) FM synthesizer modeled on the Yamaha DX7 (VST/AU/LV2); loads DX7 SysEx cartridges. ([GitHub](https://github.com/asb2m10/dexed) ![](https://shvyac.github.io/b/asb2m10/dexed.svg))
- [OctaSine](https://www.octasine.com/) - Free, open-source (AGPL-3.0, Rust) four-operator FM synthesizer inspired by FM8 and the Elektron Monomachine (VST2/CLAP; macOS, Windows, Linux). Last release v0.9.1 (Jul 2024). ([GitHub](https://github.com/greatest-ape/OctaSine) ![](https://shvyac.github.io/b/greatest-ape/OctaSine.svg))
- [Vital](https://vital.audio/) - Spectral warping wavetable synthesizer (free + paid tiers).
- [ZynAddSubFX](https://zynaddsubfx.sourceforge.io/) - Classic open-source softsynth (additive / subtractive / pad). ([GitHub](https://github.com/zynaddsubfx/zynaddsubfx) ![](https://shvyac.github.io/b/zynaddsubfx/zynaddsubfx.svg))
- [Hydrogen](https://github.com/hydrogen-music/hydrogen) ![](https://shvyac.github.io/b/hydrogen-music/hydrogen.svg) - Open-source drum machine / pattern sequencer (Linux-focused; cross-builds available).
- [Furnace](https://github.com/tildearrow/furnace) ![](https://shvyac.github.io/b/tildearrow/furnace.svg) - Free, open-source multi-system chiptune tracker emulating dozens of sound chips (Genesis, NES, Game Boy, C64, OPL, etc.); compatible with DefleMask modules. Windows, macOS, Linux.
- [Shortcircuit XT](https://github.com/surge-synthesizer/shortcircuit-xt) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/surge-synthesizer/shortcircuit-xt.svg) - Free, open-source sampler instrument from the Surge Synth Team, reviving Vember Audio's Shortcircuit.

---

## Music visualization

Real-time visuals driven by audio or MIDI.

- [projectM](https://github.com/projectM-visualizer/projectm) ![](https://shvyac.github.io/b/projectM-visualizer/projectm.svg) - Cross-platform, open-source music visualization library that is MilkDrop-compatible, rendering real-time audio-reactive visuals via OpenGL.
- [MilkDrop](https://www.geisswerks.com/milkdrop/) - Classic hardware-accelerated music visualization plugin for Winamp by Ryan Geiss; beat-synced user "presets."
- [Advanced Visualization Studio (AVS)](https://github.com/visbot/vis_avs) ![](https://shvyac.github.io/b/visbot/vis_avs.svg) - Winamp visualization plugin by Nullsoft for building custom visual effect chains (open-sourced AVS 2.81d code).
- [G-Force](https://www.soundspectrum.com/g-force/) - Music visualization plugin by Andy O'Meara (SoundSpectrum) known for detailed, organic 3D visuals.
- [harmony_visualizer](https://github.com/Frieve-A/harmony_visualizer) ![](https://shvyac.github.io/b/Frieve-A/harmony_visualizer.svg) - Tool by Frieve-A for visualizing the harmony of MIDI input.
- [Audio Visualizer Online](https://audiovisualizeronline.com/) - Free, zero-upload browser audio visualizer using Web Audio API, Canvas 2D, and WebCodecs to export 1080p MP4, 32-bit RGBA transparent PNG-in-MOV overlays, GIF, and vector SVG soundwaves (core container primitives MIT open-source on [GitHub](https://github.com/soler-yang/webcodecs-audio-visualizer-starter)).
- [MV Buddy](https://mvbuddy.com/guides/audio-visualizer) ![](https://shvyac.github.io/b/new.svg) - Turn an MP3 into a waveform or spectrum video in the browser. Exports MP4 with the original MP3 audio, up to 5 minutes and 24 MB.

---

## Audio analysis & metering

Spectrograms, MIR tools, loudness meters, and review utilities.

- [Sonic Visualiser](https://www.sonicvisualiser.org/) - Open-source app for detailed visualization, analysis, and annotation of music recordings; Vamp feature plugins. ([GitHub](https://github.com/sonic-visualiser/sonic-visualiser) ![](https://shvyac.github.io/b/sonic-visualiser/sonic-visualiser.svg))
- [Spek](https://github.com/alexkay/spek) ![](https://shvyac.github.io/b/alexkay/spek.svg) - Lightweight open-source acoustic spectrum analyser (spectrogram) for checking encodes and transfers. Last release 0.8.5 (2023); the former spek.cc domain no longer hosts the project.
- [Prism](https://github.com/Boof2015/prism) ![](https://shvyac.github.io/b/Boof2015/prism.svg) - Free open-source meter/visualizer rack (spectrum, scope, vectorscope, spectrogram, VU, LUFS) as a desktop app, VST3/AU/CLAP plugins, and a terminal UI.
- [Vamp plugins](https://vamp-plugins.org/) - Plugin API and collection for audio feature extraction used by Sonic Visualiser and related tools.
- [librosa](https://librosa.org/) - Python library for music and audio analysis (spectrograms, MFCCs, onset/beat, MIR pipelines). ([GitHub](https://github.com/librosa/librosa) ![](https://shvyac.github.io/b/librosa/librosa.svg))
- [aubio](https://aubio.org/) - C/Python library and CLI tools for onset, pitch, tempo, beat, and MFCC analysis. ([GitHub](https://github.com/aubio/aubio) ![](https://shvyac.github.io/b/aubio/aubio.svg))
- [Frieve's Sound Toolbox](https://github.com/Frieve-A/sound_toolbox) ![](https://shvyac.github.io/b/Frieve-A/sound_toolbox.svg) - Browser-based sound tools by Frieve-A: preview player, ABX tester, digital sampling visualizer, and more.
- [DIP Bench](https://github.com/Frieve-A/dipbench) ![](https://shvyac.github.io/b/Frieve-A/dipbench.svg) - Digital piano benchmark tool by Frieve-A.
- [Audio Review](https://github.com/Frieve-A/audioreview) ![](https://shvyac.github.io/b/Frieve-A/audioreview.svg) - Source for an audio equipment review site by Frieve-A with objective evaluations of headphones, speakers, and amplifiers.
- [ABX Blind Test](https://theaudiostuff.com/tools/abx-test/) - Browser-based ABX tester with built-in test pairs or two files of your own, level matching and a fixed round count; runs locally, no upload.
- [ToneSeam WAV Loop Point Checker](https://toneseam.com/wav-loop-checker/) ![](https://shvyac.github.io/b/new.svg) - Free browser tool for inspecting WAV loop points and MIDI root notes locally. Includes matching test files with and without loop markers.
- [NeuralNote](https://github.com/DamRsn/NeuralNote) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/DamRsn/NeuralNote.svg) - Open-source (Apache-2.0) audio plugin for audio-to-MIDI transcription using deep learning.

---

## DJ & live

- [Mixxx](https://mixxx.org/) - Free, open-source DJ software with beatmatching, effects, MIDI/HID controllers, and library management. ([GitHub](https://github.com/mixxxdj/mixxx) ![](https://shvyac.github.io/b/mixxxdj/mixxx.svg))
- [Sonic Pi](https://sonic-pi.net/) - Free, open-source live-coding music synth for performance and education; write code to make music in real time. v5 released Aug 2026. Windows, macOS, Linux, Raspberry Pi. ([GitHub](https://github.com/sonic-pi-net/sonic-pi) ![](https://shvyac.github.io/b/sonic-pi-net/sonic-pi.svg))

---

## Voice typing & text-to-speech

- [Wispr Flow](https://wisprflow.ai/) - AI voice dictation that turns speech into polished text in any app; Mac, Windows, iPhone, and Android, with a free tier. *(closed source)*
- [Speechify](https://speechify.com/) - Text-to-speech reader with 1,000+ voices in 60+ languages, adjustable speed, voice typing, and OCR scanning; Mac, Windows, iOS, Android, and browser extensions. *(closed source)*
- [VoxtMini](https://actnow.dev/voxtmini) - Open-source voice typing for Apple silicon Macs: speak in any app and cleaned-up text appears at the cursor; it can also translate or rewrite the selected text. Runs on local models by default, in English, Chinese, and Japanese. Free. ([GitHub](https://github.com/hehehai/VoxtMini))

---

## Infrastructure & I/O

Low-latency audio plumbing used under many Linux (and some cross-platform) tools.

- [JACK](https://jackaudio.org/) - Professional low-latency audio connection kit; still central to many Linux studio graphs.
- [PipeWire](https://pipewire.org/) - Modern Linux multimedia server that can replace/bridge PulseAudio and JACK for apps and pro-audio graphs.
- [SonoBus](https://sonobus.net/) - Open-source, low-latency peer-to-peer network audio streaming for remote jamming and collaboration; standalone and plugin. Last release v1.7.2 (Dec 2023). ([GitHub](https://github.com/sonosaurus/sonobus) ![](https://shvyac.github.io/b/sonosaurus/sonobus.svg))
- [MicDrop](https://github.com/maskarauder/MicDrop) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/maskarauder/MicDrop.svg) - Open-source audio bridge for checking a Windows 11 mix on up to four Android phones or iPhones over Wi-Fi. Free desktop and developer builds, paid store apps.

---

## Libraries & frameworks

Building blocks for apps, plugins, and research code.

- [JUCE](https://juce.com/) - See [Plugin hosts & formats](#plugin-hosts--formats).
- [librosa](https://librosa.org/) / [aubio](https://aubio.org/) - See [Audio analysis & metering](#audio-analysis--metering).
- [Pedalboard](https://spotify.github.io/pedalboard/) - Spotify's Python library for reading/writing audio and applying studio effects; hosts VST3/AU plugins and is fast enough for ML data augmentation. GPL-3.0. ([GitHub](https://github.com/spotify/pedalboard) ![](https://shvyac.github.io/b/spotify/pedalboard.svg))
- [FAUST](https://faust.grame.fr/) - Functional programming language for DSP and sound synthesis by GRAME; compiles to C++, Rust, WebAssembly, JSFX, and more, and generates plugins and standalone apps from one source. ([GitHub](https://github.com/grame-cncm/faust) ![](https://shvyac.github.io/b/grame-cncm/faust.svg))

---

## Related lists

- [OpenAudio](https://github.com/webprofusion/OpenAudio) ![](https://shvyac.github.io/b/webprofusion/OpenAudio.svg) - Catalog of open-source audio apps, plugins, and libraries.
- [awesome-linuxaudio](https://github.com/nodiscc/awesome-linuxaudio) ![](https://shvyac.github.io/b/nodiscc/awesome-linuxaudio.svg) - Extensive Linux audio software list (DAWs, synths, effects, utilities).
- [awesome-audio-dsp](https://github.com/BillyDM/awesome-audio-dsp) ![](https://shvyac.github.io/b/BillyDM/awesome-audio-dsp.svg) - Audio DSP resources, open-source plugins, and learning material.
- [Linux DAW](https://linuxdaw.org/) - Curated Linux DAW / plugin directory.
- [awesome.re](https://awesome.re/) - Awesome manifesto.

---

## Contributing

Contributions welcome — open a pull request to add a tool, fix a broken link, or suggest a category.

Prefer **durable official / docs URLs**, short blurbs, and tools that are shipping. Keep product names; mark open-source clearly when helpful.

## License

See [LICENSE](LICENSE).

## shvyac's awesome lists

All curated lists maintained by [shvyac](https://github.com/shvyac):

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![](https://shvyac.github.io/b/_/awesome-ai-dev-tools.svg)
- [awesome-ai-image-video-music](https://github.com/shvyac/awesome-ai-image-video-music) ![](https://shvyac.github.io/b/_/awesome-ai-image-video-music.svg)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![](https://shvyac.github.io/b/_/awesome-AI-Powered-Executive-Dashboards.svg)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![](https://shvyac.github.io/b/_/awesome-ai-tool-for-mechanical-engineering.svg)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![](https://shvyac.github.io/b/_/awesome-audio-softwares.svg)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![](https://shvyac.github.io/b/_/awesome-automotive-cae.svg)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![](https://shvyac.github.io/b/_/awesome-automotive-todo-mcp.svg)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![](https://shvyac.github.io/b/_/awesome-azure-ai-dynamics365-security.svg)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![](https://shvyac.github.io/b/_/awesome-ballroom-dance.svg)
- [awesome-cad-cam-cae](https://github.com/shvyac/awesome-cad-cam-cae) ![](https://shvyac.github.io/b/_/awesome-cad-cam-cae.svg)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![](https://shvyac.github.io/b/_/awesome-cms-ai.svg)
- [awesome-compute-cluster-ai](https://github.com/shvyac/awesome-compute-cluster-ai) ![](https://shvyac.github.io/b/_/awesome-compute-cluster-ai.svg)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![](https://shvyac.github.io/b/_/awesome-dashboards-visualization.svg)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![](https://shvyac.github.io/b/_/awesome-ghost-artists.svg)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![](https://shvyac.github.io/b/_/awesome-hamradio.svg)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![](https://shvyac.github.io/b/_/awesome-hpc.svg)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![](https://shvyac.github.io/b/_/awesome-iso27001-isms-tools.svg)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![](https://shvyac.github.io/b/_/awesome-local-llm.svg)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![](https://shvyac.github.io/b/_/awesome-m5stack-arduino.svg)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![](https://shvyac.github.io/b/_/awesome-map-gis.svg)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![](https://shvyac.github.io/b/_/awesome-mcp-ai.svg)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![](https://shvyac.github.io/b/_/awesome-meshless-cae.svg)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![](https://shvyac.github.io/b/_/awesome-online-services.svg)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![](https://shvyac.github.io/b/_/awesome-open-source-solvers.svg)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![](https://shvyac.github.io/b/_/awesome-osint-ai.svg)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![](https://shvyac.github.io/b/_/awesome-physical-ai-kaizen.svg)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![](https://shvyac.github.io/b/_/awesome-quantum.svg)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![](https://shvyac.github.io/b/_/awesome-redmine-ai.svg)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![](https://shvyac.github.io/b/_/awesome-requirements-system-ai.svg)
- [awesome-reverse-engineering-ai](https://github.com/shvyac/awesome-reverse-engineering-ai) ![](https://shvyac.github.io/b/_/awesome-reverse-engineering-ai.svg)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![](https://shvyac.github.io/b/_/awesome-trading-stock.svg)
- [awesome-vpn-router-security](https://github.com/shvyac/awesome-vpn-router-security) ![](https://shvyac.github.io/b/_/awesome-vpn-router-security.svg)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![](https://shvyac.github.io/b/_/awesome-web-app-design.svg)
