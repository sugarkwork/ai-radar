---
name: "Xybrid"
genre: "tts-audio"
url: "https://github.com/xybrid-ai/xybrid"
repo: "xybrid-ai/xybrid"
license: "Apache-2.0"
stars: 555
language: "Rust"
created: "2025-12-13"
updated: "2026-12-31"
forks: 68
open_issues: 69
commits_30d: 85
commit_cadence: "daily"
commits_90d: 100
size_kb: 456543
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるUnityのKokoro例、独自モデルファイルの読み込み、YAMLによる複数モデル連携、Space Jarvの実行条件は、提供されたREADME本文では確認できない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/cutetoxicguy/status/2138658940988649626"]
fetched_at: "2026-12-31T19:23:35.364342+00:00"
---

# Xybrid

## 出来ること

- READMEは、LLM・音声認識（ASR）・音声合成（TTS）をアプリやゲーム内でネイティブ実行するSDKと説明している。Flutter、Swift、Kotlin、React Native、Unity、Rust向けの案内があり、Python SDKとWeb previewにも言及がある。例ではKokoroモデルにテキストを渡し、24 kHz WAV音声を得る。

## 目的・背景

- READMEは、プライベートかつオフラインで、クラウドを必要とせずアプリやゲーム内でモデルを動かす用途を掲げている。

## 依存関係

- SDKや対象プラットフォームによって条件が異なる。READMEの例ではFlutter、Kotlin、Swift、React Native向けの各パッケージを使う。React Nativeは0.76以降のNew ArchitectureまたはExpo SDK 52以降のdevelopment buildが必要。KotlinはAndroid 10（API 29）以降で、レジストリからモデルをダウンロードする場合はネットワーク権限が必要とされる。

## 実行条件

- READMEにある条件はSDKごとに異なる。FlutterはiOS 16、macOS 14、Android 10（API 29）以降。KotlinはAndroid 10（API 29）以降で、Phononの例はarm64-v8a端末上のcoroutineで実行する。React NativeはNew Architectureを使うReact Native 0.76以降、またはExpo SDK 52以降のdevelopment buildが必要で、Expo Goではネイティブモジュールを読み込めない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのFlutter例では`Xybrid.model('kokoro-82m').load()`でモデルを読み込み、`model.run(XybridEnvelope.text('Hello world'))`にテキストを渡すと24 kHz WAV音声を得る。ほかのSDKの導入方法と条件はREADME内の各プラットフォーム節を参照。

## 変更履歴

- 2026-12-31: 初回登録
