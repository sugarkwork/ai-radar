---
name: "say48"
genre: "tts-audio"
url: "https://github.com/arjunindia/say48"
repo: "arjunindia/say48"
license: "unknown"
stars: 2
language: "Python"
created: "2026-12-24"
updated: "2026-12-26"
forks: 0
open_issues: 0
commits_30d: 16
commit_cadence: "weekly"
commits_90d: 16
size_kb: 2535
archived: false
flags: ["unverified"]
risk_notes: "CPUで約0.2 RTF、音質向上、長文時の崩れの軽減などはREADMEにある作者の説明で、独立した実測・検証は未確認。READMEに対応する自然言語の記載はないため不明。READMEの案内ではWindows x86とAVX2対応CPUが必須。記載された配布手順はWindows向けPython 3.12 wheelを使う例で、他のOSや実行条件は確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/ai_hakase_/status/2138116120003449111"]
fetched_at: "2026-12-30T13:30:18.027969+00:00"
---

# say48

## 出来ること

- NeuTTS Mini 1を使うPython APIとCLI。録音から声のベクトルを作って.mtvx形式で保存し、その声で文章を音声合成できる。READMEにはストリーミング実行と、出力音声のアップサンプリング機能も記載されている。これらの機能や音質・速度に関する説明は作者の記述で、独立検証は未確認。

## 目的・背景

- READMEによると、NeuTTSの既存ツールを使いやすくまとめ、モデル重みを.ttsrxの単一バンドルにまとめる仕組みや、音声と入力した文字起こしを.mtvxにまとめる形式を追加したプロジェクト。作者は、長い入力でモデルが語句を飛ばしたり音声が崩れたりする問題への対応として文単位に分割すると説明している。

## 依存関係

- READMEは、TTS部分がNeuTTSのコードに基づき、アップサンプリング部分がHierSpeech++由来のコードとモデルを使うと説明している。アップサンプリングのネイティブコードはC、AVX2、OpenMPを使うとの記載がある。モデル重みはパッケージに同梱されず、NeuTTSモデルのバンドルまたはローカルモデルフォルダを用意する手順が示されている。

## 実行条件

- READMEはx86アーキテクチャとAVX2対応プロセッサを必須とし、作者の説明ではApple Siliconは未対応。Quick startにはWindows向けcp312 wheelのインストール例がある。CLIでは--bundle、--models-dirまたはSAY48_MODELS_DIRでモデルを指定できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のWindows向け例では、先にHugging FaceからNeuTTSモデルの.ttsrxバンドルを用意し、cp312 wheelをインストールする。CLIは`say48 voice.mtvx "Hello there" --bundle say48.ttsrx --out out.wav`の形式で実行する。Pythonでは`clone_voice(...)`で録音から.mtvxを作り、`VoiceTTS(...).generate(...)`で合成する例がある。音声クローニングは、利用許可のある声だけを対象にするようREADMEに注意書きがある。

## 変更履歴

- 2026-12-30: 初回登録
