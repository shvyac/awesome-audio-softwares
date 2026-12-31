# Awesome Audio Softwares（日本語）

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[English README](README.md)

音声処理・音楽制作・可視化・解析に役立つソフトウェアのキュレーションリストです。DAW、エディタ、プラグインホスト、オープンソースツール、ビジュアライゼーション、解析ツールをカバーします。 バッジは GitHub の統計(⭐ スター数・最新リリース日 YYYY/MM/DD・最終コミット)を示し、[shvyac/b](https://github.com/shvyac/b) が毎日更新します。

## 目次

- [DAW](#daw)
- [オーディオエディタ](#オーディオエディタ)
- [プラグインホストとフォーマット](#プラグインホストとフォーマット)
- [エフェクト・処理](#エフェクト処理)
- [シンセ・モジュラー](#シンセモジュラー)
- [音楽ビジュアライゼーション](#音楽ビジュアライゼーション)
- [オーディオ解析・メーター](#オーディオ解析メーター)
- [DJ・ライブ](#djライブ)
- [音声入力・TTS](#音声入力tts)
- [インフラ・I/O](#インフラio)
- [ライブラリ・フレームワーク](#ライブラリフレームワーク)
- [関連リスト](#関連リスト)
- [コントリビューション](#コントリビューション)
- [shvyac の awesome リスト](#shvyac-の-awesome-リスト)

---

## DAW

マルチトラック録音、MIDI、ミキシング、アレンジ向けのデジタル・オーディオ・ワークステーション。

### オープンソース / 無料

- [Ardour](https://ardour.org/) - プロ向けオープンソース DAW。オーディオ/MIDI 録音・ミキシング・オートメーション、プラグインホスト（LV2、VST2/VST3、AU、LADSPA）。Linux / macOS / Windows。9.x 系（2026年2月の 9.0 から）で Region FX、ピアノロール編集、マルチタッチ対応、キー/スケール対応を追加。9.10 までポイントリリースが続いている。
- [SoundCraft](https://getartcraft.com/apps/soundcraft) ![](https://shvyac.github.io/b/storytold/soundcraft.svg) - ArtCraft チームが純 Rust でゼロから書いたオープンソース(Apache-2.0)の DAW。マルチトラック編集、プラグイン・センド・オートメーション付きミキサー、MIDI、録音、バウンス。macOS・Windows・Linux・FreeBSD とブラウザ(WebAssembly)で動作し、`soundcraft-cli mcp` で AI エージェントから操作可能。プレアルファ。 ([GitHub](https://github.com/storytold/soundcraft))
- [LMMS](https://lmms.io/) - エレクトロニック向けオープンソース DAW。パターンシーケンス、ピアノロール、内蔵シンセ/エフェクト、VST/SoundFont。1.3 系はアルファ版（1.3.0-alpha.2、2026年9月）で安定版に向けて開発中。([GitHub](https://github.com/LMMS/lmms) ![](https://shvyac.github.io/b/LMMS/lmms.svg))
- [Qtractor](https://qtractor.sourceforge.io/) - Qt ベースの Linux DAW。MIDI/オーディオ、JACK 親和のルーティング。
- [Zrythm](https://www.zrythm.org/) - タイムライン編集・オートメーション・LV2/VST/CLAP 対応の現代的 GPL DAW。v2（C++/Qt で書き直し）は 2026 年時点でアルファテスト中。
- [Stargate](https://github.com/stargatedaw/stargate) ![](https://shvyac.github.io/b/stargatedaw/stargate.svg) - ルーティング行列と内蔵プラグインを備えた軽量クロスプラットフォーム DAW。低スペック向けも意識。
- [openDAW](https://opendaw.studio/) - インストールや登録不要でブラウザ上で動く無料オープンソースの Web DAW。音楽教育向けを重視。AGPL-3.0 と商用ライセンスのデュアルライセンス。([GitHub](https://github.com/andremichelle/openDAW) ![](https://shvyac.github.io/b/andremichelle/openDAW.svg))
- [Waveform Free](https://www.tracktion.com/products/waveform-free) - Tracktion Waveform の無料版（現行は Waveform Free 14）。プラグインホスト付きのフル DAW（登録が必要）。
- [Cakewalk Sonar](https://www.cakewalk.com/sonar) - フル機能の Windows DAW。提供終了した Cakewalk by BandLab（旧 SONAR 系）の後継。メンバーシップ不要の無料ティアあり、既存の `.cwp` プロジェクトも開ける。Windows 11 が必要。

### 商用（参考）

広く使われる商用 DAW。相互運用やワークフローの文脈用。

- [REAPER](https://www.reaper.fm/) - 軽量でスクリプト性の高い DAW（Cockos）。幅広いプラグイン形式（VST/VST3/AU/CLAP/LV2/JS）と寛容な評価ライセンス。([cockos.com/reaper](https://www.cockos.com/reaper/))
- [Ableton Live](https://www.ableton.com/live/) - セッション/アレンジ型。エレクトロニックとライブ向けに人気（Live 12）。
- [Logic Pro](https://www.apple.com/logic-pro/) - Apple の macOS/iPad DAW。内蔵音源とミキシングが充実。買い切りのほか、サブスクリプションの Apple Creator Studio バンドルにも含まれる。
- [FL Studio](https://www.image-line.com/fl-studio/) - パターン/プレイリスト中心の DAW（Image-Line）。ビートメイキングに強い。
- [Cubase](https://www.steinberg.net/cubase/) - Steinberg の定番制作 DAW。VST エコシステムの起点。
- [Bitwig Studio](https://www.bitwig.com/) - モジュラー/クリップランチャー型。The Grid と変調・ルーティングが特徴。

---

## オーディオエディタ

録音、クリーンアップ、ポッドキャスト、ファイル編集向け。

- [Audacity](https://www.audacityteam.org/) - 無料オープンソースのマルチトラック音声エディタ/レコーダ。ポッドキャストや簡易編集に定番。VST3/Nyquist。Audacity 4（2026年9月。2026年11月の 4.0.2 でクラッシュやプロジェクト破損を修正、4.1 を開発中）は Qt ベースで作り直され、非破壊・重ね/グループ化可能なクリップ、UI 刷新、ワークスペース、新プロジェクト形式 `.aup4` を導入。MIDI トラック・ミキサー・マクロは 4.0 では未搭載で、3.7.x 系も引き続き修正版が出ている。([GitHub](https://github.com/audacity/audacity) ![](https://shvyac.github.io/b/audacity/audacity.svg)、[変更履歴](https://www.audacityteam.org/changelog/))
- [Tenacity](https://tenacityaudio.org/) - Audacity のコミュニティフォーク。libre 寄りの既定とプラグイン形式（VST、LV2、LADSPA、AU）。開発は Codeberg で行われ GitHub は読み取り専用ミラー。1.3.5（2026年7月）でネイティブ ASIO、Windows on ARM、macOS ビルド復活。([Codeberg](https://codeberg.org/tenacityteam/tenacity))
- [Ocenaudio](https://www.ocenaudio.com/) - リアルタイムエフェクトプレビュー、VST、強力なスペクトログラムを備えた無料クロスプラットフォームエディタ。

---

## プラグインホストとフォーマット

スタンドアロンホストとプラグインが出荷される形式。

- [Carla](https://kx.studio/Applications:Carla) - モジュラー型プラグインホスト（KXStudio）。LADSPA、DSSI、LV2、VST2/VST3、AU、SF2/SFZ。JACK およびネイティブドライバ。([GitHub](https://github.com/falkTX/Carla) ![](https://shvyac.github.io/b/falkTX/Carla.svg))
- [LV2](https://lv2plug.in/) - Linux を中心に広く使われるオープンなプラグイン規格（LADSPA/DSSI 系の後継）。
- [CLAP](https://cleveraudio.org/) - 現代的なオープンプラグイン API（CLever Audio Plugin）。ホスト/プラグイン対応が拡大中。
- [JUCE](https://juce.com/) - 多くの商用・OSS オーディオアプリ/プラグインに使われるクロスプラットフォーム C++ フレームワーク。

---

## エフェクト・処理

FX スイート、リスニング向けツール、処理チェーン。

- [LSP Plugins](https://lsp-plug.in/) - EQ・ダイナミクス・メーター・空間系など大規模なオープンソースプロセッサ群（LV2/LADSPA/VST/CLAP およびスタンドアロン）。
- [EffeTune](https://github.com/Frieve-A/effetune) ![](https://shvyac.github.io/b/Frieve-A/effetune.svg) - Frieve-A による、音楽鑑賞体験を向上させる無料のリアルタイムオーディオエフェクトプロセッサー。EQ・真空管アンプ・ルーム補正・ビジュアライザーなど 100 種以上のエフェクトを Web/PWA、デスクトップアプリ、Chrome/Edge 拡張、VST3 で提供。
- [Airwindows Consolidated](https://www.airwindows.com/consolidated/) - Chris Johnson による無料・MIT ライセンスの Airwindows エフェクト全種を 1 つにまとめたプラグイン（CLAP/VST3/AU/LV2、macOS/Windows/Linux）。
- [ZL Equalizer](https://zl-audio.github.io/plugins/zlequalizer2/) - 無料オープンソース（AGPL-3.0）のダイナミックイコライザープラグイン（VST3/AU/LV2/AAX、Windows/macOS/Linux）。([GitHub](https://github.com/ZL-Audio/ZLEqualizer) ![](https://shvyac.github.io/b/ZL-Audio/ZLEqualizer.svg))
- [Neural Amp Modeler](https://www.neuralampmodeler.com/) - ニューラルネットでギターアンプ/ペダルをキャプチャ・再生する無料オープンソースプラグイン。コミュニティのモデルが豊富。([GitHub](https://github.com/sdatkinson/NeuralAmpModelerPlugin) ![](https://shvyac.github.io/b/sdatkinson/NeuralAmpModelerPlugin.svg))
- [Ultimate Vocal Remover](https://github.com/Anjok07/ultimatevocalremovergui) ![](https://shvyac.github.io/b/Anjok07/ultimatevocalremovergui.svg) - Demucs や MDX-Net などのモデルを使う AI ステム分離（ボーカル/伴奏/ドラム等）のオープンソース GUI。
- [The Infinite Crate](https://magenta.withgoogle.com/infinite-crate) - Google Magenta による、リアルタイム音楽生成モデル Lyria RealTime を DAW に持ち込み、テキストプロンプトからサンプリング素材を生成できるプラグイン（VST3/AU、macOS/Windows）。2026年3月に Apache-2.0 でオープンソース化。([GitHub](https://github.com/magenta/the-infinite-crate) ![](https://shvyac.github.io/b/magenta/the-infinite-crate.svg))
- ホスト内蔵 FX - 上記 DAW の多くは有用な EQ・ダイナミクス・ディレイ・リバーブを同梱。主要チェーンは耐久性のある公式ドキュメントを優先。

---

## シンセ・モジュラー

楽器、モジュラー環境、ドラムマシン。

- [VCV Rack](https://vcvrack.com/) - 仮想 Eurorack モジュラーシンセ。無料の Rack Free と商用モジュール。DAW プラグインあり。
- [Cardinal](https://cardinal.kx.studio/) - VCV Rack 系のオープンソースモジュラー（プラグイン/スタンドアロン）。([GitHub](https://github.com/DISTRHO/Cardinal) ![](https://shvyac.github.io/b/DISTRHO/Cardinal.svg))
- [plugdata](https://plugdata.org/) - Pure Data をプラグイン（VST3/AU/LV2/CLAP）およびスタンドアロンで使える、モダンなビジュアルパッチング GUI。([GitHub](https://github.com/plugdata-team/plugdata) ![](https://shvyac.github.io/b/plugdata-team/plugdata.svg))
- [Bespoke Synth](https://bespokesynth.com/) - ノードベースのモジュラーシンセ/DAW ハイブリッド。複雑なルーティングと VST ホスト。([GitHub](https://github.com/BespokeSynth/BespokeSynth) ![](https://shvyac.github.io/b/BespokeSynth/BespokeSynth.svg))
- [Surge XT](https://surge-synthesizer.github.io/) - オープンソースのハイブリッドシンセ（ウェーブテーブル/FM など）。VST3/AU/LV2/CLAP。([GitHub](https://github.com/surge-synthesizer/surge) ![](https://shvyac.github.io/b/surge-synthesizer/surge.svg))
- [OB-Xf](https://github.com/surge-synthesizer/OB-Xf) ![](https://shvyac.github.io/b/surge-synthesizer/OB-Xf.svg) - Surge Synth Team による、Oberheim OB-X に着想を得た無料オープンソース（GPL-3.0）のバーチャルアナログシンセ。OB-Xd を現代化した後継。2026 年に安定版 1.0 をリリース（macOS/Windows/Linux）。
- [Dexed](https://asb2m10.github.io/dexed/) - Yamaha DX7 をモデルにしたオープンソース（GPL-3.0）の FM シンセプラグイン（VST/AU/LV2）。DX7 の SysEx カートリッジを読み込み可能。([GitHub](https://github.com/asb2m10/dexed) ![](https://shvyac.github.io/b/asb2m10/dexed.svg))
- [OctaSine](https://www.octasine.com/) - FM8 や Elektron Monomachine に着想を得た 4 オペレーターの無料オープンソース（AGPL-3.0、Rust 製）FM シンセ（VST2/CLAP、macOS/Windows/Linux）。最終リリースは v0.9.1（2024年7月）。([GitHub](https://github.com/greatest-ape/OctaSine) ![](https://shvyac.github.io/b/greatest-ape/OctaSine.svg))
- [Vital](https://vital.audio/) - スペクトルワーピング型ウェーブテーブルシンセ（無料＋有料ティア）。
- [ZynAddSubFX](https://zynaddsubfx.sourceforge.io/) - 定番オープンソースソフトシンセ（加算/減算/パッド）。([GitHub](https://github.com/zynaddsubfx/zynaddsubfx) ![](https://shvyac.github.io/b/zynaddsubfx/zynaddsubfx.svg))
- [Hydrogen](https://github.com/hydrogen-music/hydrogen) ![](https://shvyac.github.io/b/hydrogen-music/hydrogen.svg) - オープンソースのドラムマシン/パターンシーケンサ（Linux 中心、他 OS ビルドあり）。
- [Furnace](https://github.com/tildearrow/furnace) ![](https://shvyac.github.io/b/tildearrow/furnace.svg) - 数十種類の音源チップ（メガドライブ、ファミコン、ゲームボーイ、C64、OPL など）をエミュレートする無料オープンソースのマルチシステム・チップチューン・トラッカー。DefleMask モジュール互換。Windows / macOS / Linux。
- [Shortcircuit XT](https://github.com/surge-synthesizer/shortcircuit-xt) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/surge-synthesizer/shortcircuit-xt.svg) - Surge Synth Team による無料のオープンソース・サンプラー音源。Vember Audio の Shortcircuit を復活させたもの。

---

## 音楽ビジュアライゼーション

オーディオや MIDI に反応するリアルタイムビジュアル。

- [projectM](https://github.com/projectM-visualizer/projectm) ![](https://shvyac.github.io/b/projectM-visualizer/projectm.svg) - MilkDrop 互換のクロスプラットフォーム OSS 音楽ビジュアライゼーションライブラリ。OpenGL でリアルタイム描画。
- [MilkDrop](https://www.geisswerks.com/milkdrop/) - Ryan Geiss による Winamp 用の定番ハードウェア加速ビジュアライザ。ビート同期のユーザー「プリセット」。
- [Advanced Visualization Studio (AVS)](https://github.com/visbot/vis_avs) ![](https://shvyac.github.io/b/visbot/vis_avs.svg) - Nullsoft による Winamp 用ビジュアライザ。独自エフェクトチェーンを構築可能（オープンソース化された AVS 2.81d のコード）。
- [G-Force](https://www.soundspectrum.com/g-force/) - Andy O'Meara（SoundSpectrum）による人気ビジュアライザ。精巧で有機的な 3D ビジュアル。
- [harmony_visualizer](https://github.com/Frieve-A/harmony_visualizer) ![](https://shvyac.github.io/b/Frieve-A/harmony_visualizer.svg) - Frieve-A による、MIDI 入力のハーモニー可視化ツール。
- [MV Buddy](https://mvbuddy.com/guides/audio-visualizer) ![](https://shvyac.github.io/b/new.svg) - ブラウザ上で MP3 から波形やスペクトラムの動画を作成。元の MP3 音声を再エンコードせずに MP4 に書き出せます（5 分・24 MB まで）。

---

## オーディオ解析・メーター

スペクトログラム、MIR、ラウドネスメーター、レビュー用ユーティリティ。

- [Sonic Visualiser](https://www.sonicvisualiser.org/) - 音楽録音の詳細な可視化・解析・注釈向けオープンソースアプリ。Vamp フィーチャプラグイン対応。([GitHub](https://github.com/sonic-visualiser/sonic-visualiser) ![](https://shvyac.github.io/b/sonic-visualiser/sonic-visualiser.svg))
- [Spek](https://github.com/alexkay/spek) ![](https://shvyac.github.io/b/alexkay/spek.svg) - エンコードや転送確認向けの軽量オープンソース音響スペクトル解析（スペクトログラム）。最終リリースは 0.8.5（2023年）。旧ドメイン spek.cc は現在プロジェクトのサイトではない。
- [Prism](https://github.com/Boof2015/prism) ![](https://shvyac.github.io/b/Boof2015/prism.svg) - スペクトラム、オシロ、ベクトルスコープ、スペクトログラム、VU、LUFS などを備えた無料 OSS メーター/ビジュアライザ（デスクトップアプリ、VST3/AU/CLAP プラグイン、ターミナル UI）。
- [Vamp plugins](https://vamp-plugins.org/) - Sonic Visualiser などで使う音声特徴抽出プラグイン API/コレクション。
- [librosa](https://librosa.org/) - 音楽・音声解析向け Python ライブラリ（スペクトログラム、MFCC、onset/beat、MIR）。([GitHub](https://github.com/librosa/librosa) ![](https://shvyac.github.io/b/librosa/librosa.svg))
- [aubio](https://aubio.org/) - onset・ピッチ・テンポ・ビート・MFCC 向け C/Python ライブラリと CLI。([GitHub](https://github.com/aubio/aubio) ![](https://shvyac.github.io/b/aubio/aubio.svg))
- [Frieve's Sound Toolbox](https://github.com/Frieve-A/sound_toolbox) ![](https://shvyac.github.io/b/Frieve-A/sound_toolbox.svg) - Frieve-A によるブラウザ上のサウンド関連ツール集。プレビュープレーヤー、ABX テスター、デジタルサンプリングビジュアライザーなど。
- [DIP Bench](https://github.com/Frieve-A/dipbench) ![](https://shvyac.github.io/b/Frieve-A/dipbench.svg) - Frieve-A によるデジタルピアノのベンチマークツール。
- [Audio Review](https://github.com/Frieve-A/audioreview) ![](https://shvyac.github.io/b/Frieve-A/audioreview.svg) - Frieve-A による、ヘッドフォン・スピーカー・アンプなどを客観評価するレビューサイトのソース。
- [ToneSeam WAV Loop Point Checker](https://toneseam.com/wav-loop-checker/) ![](https://shvyac.github.io/b/new.svg) - WAV のループポイントと MIDI ルートノートをローカルで確認できる無料のブラウザツール。ループマーカーあり・なしの対応テストファイル付き。
- [NeuralNote](https://github.com/DamRsn/NeuralNote) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/DamRsn/NeuralNote.svg) - ディープラーニングで音声から MIDI へ変換するオープンソース（Apache-2.0）のオーディオプラグイン。

---

## DJ・ライブ

- [Mixxx](https://mixxx.org/) - ビートマッチ、エフェクト、MIDI/HID コントローラ、ライブラリ管理を備えた無料オープンソース DJ ソフト。([GitHub](https://github.com/mixxxdj/mixxx) ![](https://shvyac.github.io/b/mixxxdj/mixxx.svg))
- [Sonic Pi](https://sonic-pi.net/) - コードを書いてリアルタイムに音楽を演奏する、演奏・教育向けの無料オープンソース・ライブコーディング音楽シンセ。2026年8月に v5 をリリース。Windows / macOS / Linux / Raspberry Pi。 ([GitHub](https://github.com/sonic-pi-net/sonic-pi) ![](https://shvyac.github.io/b/sonic-pi-net/sonic-pi.svg))

---

## 音声入力・TTS

- [Wispr Flow](https://wisprflow.ai/) - あらゆるアプリで音声を整った文章に変換する AI 音声入力。Mac / Windows / iPhone / Android 対応、無料プランあり。*(クローズドソース)*
- [Speechify](https://speechify.com/) - 60 以上の言語・1,000 以上の音声、速度調整、音声タイピング、OCR スキャンを備えたテキスト読み上げ。Mac / Windows / iOS / Android / ブラウザ拡張に対応。*(クローズドソース)*
- [VoxtMini](https://actnow.dev/voxtmini) - Apple シリコン Mac 向けのオープンソース音声入力。どのアプリでも話した内容を整えてカーソル位置に入力し、選択した文章の翻訳や書き直しもできる。標準ではローカルモデルで動作し、日本語・英語・中国語に対応。無料。([GitHub](https://github.com/hehehai/VoxtMini))

---

## インフラ・I/O

多くの Linux（および一部クロスプラットフォーム）ツールの下で使う低レイテンシ音声配管。

- [JACK](https://jackaudio.org/) - プロ向け低レイテンシ音声接続キット。Linux スタジオグラフの中核として依然重要。
- [PipeWire](https://pipewire.org/) - PulseAudio と JACK を置き換え/橋渡しできる現代的な Linux マルチメディアサーバー。
- [SonoBus](https://sonobus.net/) - リモートセッションや共同作業向けの、低レイテンシ P2P ネットワーク音声ストリーミング（OSS、スタンドアロン/プラグイン）。最終リリースは v1.7.2（2023年12月）。([GitHub](https://github.com/sonosaurus/sonobus) ![](https://shvyac.github.io/b/sonosaurus/sonobus.svg))
- [MicDrop](https://github.com/maskarauder/MicDrop) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/maskarauder/MicDrop.svg) - Windows 11 のミックスを Wi-Fi 経由で最大4台のスマートフォン（Android・iPhone）に送り、音の違いを確認できるオープンソースのツール。PC 版と開発用ビルドは無料、ストア版は有料。

---

## ライブラリ・フレームワーク

アプリ、プラグイン、研究コードの構成要素。

- [JUCE](https://juce.com/) - [プラグインホストとフォーマット](#プラグインホストとフォーマット) を参照。
- [librosa](https://librosa.org/) / [aubio](https://aubio.org/) - [オーディオ解析・メーター](#オーディオ解析メーター) を参照。
- [Pedalboard](https://spotify.github.io/pedalboard/) - Spotify による、音声の読み書きとスタジオエフェクト適用のための Python ライブラリ。VST3/AU プラグインをホストでき、機械学習のデータ拡張にも使える高速さ。GPL-3.0。 ([GitHub](https://github.com/spotify/pedalboard) ![](https://shvyac.github.io/b/spotify/pedalboard.svg))
- [FAUST](https://faust.grame.fr/) - GRAME による DSP・音響合成向けの関数型プログラミング言語。C++、Rust、WebAssembly、JSFX などへコンパイルでき、1 つのソースからプラグインやスタンドアロンアプリを生成。 ([GitHub](https://github.com/grame-cncm/faust) ![](https://shvyac.github.io/b/grame-cncm/faust.svg))

---

## 関連リスト

- [OpenAudio](https://github.com/webprofusion/OpenAudio) ![](https://shvyac.github.io/b/webprofusion/OpenAudio.svg) - オープンソースのオーディオアプリ・プラグイン・ライブラリのカタログ。
- [awesome-linuxaudio](https://github.com/nodiscc/awesome-linuxaudio) ![](https://shvyac.github.io/b/nodiscc/awesome-linuxaudio.svg) - Linux 向けオーディオソフトの大規模リスト（DAW、シンセ、エフェクト、ユーティリティ）。
- [awesome-audio-dsp](https://github.com/BillyDM/awesome-audio-dsp) ![](https://shvyac.github.io/b/BillyDM/awesome-audio-dsp.svg) - オーディオ DSP リソース、OSS プラグイン、学習素材。
- [Linux DAW](https://linuxdaw.org/) - Linux DAW / プラグインのキュレーションディレクトリ。
- [awesome.re](https://awesome.re/) - Awesome マニフェスト。

---

## コントリビューション

コントリビューション歓迎です。ツール追加、リンク切れ修正、カテゴリ提案はプルリクエストでどうぞ。

**公式/ドキュメントの耐久性のある URL**、短い説明、実出荷されているツールを優先してください。製品名はそのまま。オープンソースは明示すると分かりやすいです。

## ライセンス

[LICENSE](LICENSE) を参照してください。

## shvyac の awesome リスト

[shvyac](https://github.com/shvyac) が管理しているキュレーションリストの一覧:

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
