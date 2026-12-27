---
name: "Live Translate"
genre: "other"
url: "https://github.com/WestWaters/hermes-live-translator"
repo: "WestWaters/hermes-live-translator"
license: "MIT"
language: "Python"
archived: false
flags: ["unverified"]
risk_notes: "READMEの言語数、機能、性能値は配布者またはREADMEが引用する測定者の記述で、独立検証は未確認。クラウドモデルや音声を選ぶと、説明にあるとおりセッションのテキストまたは音声が該当サービスへ送られる。"
stars: 23
forks: 3
open_issues: 0
size_kb: 2898
created: "2026-11-11"
updated: "2026-11-26"
commits_30d: 0
commits_90d: 12
commit_cadence: "monthly"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2124714583269015935"]
fetched_at: "2026-12-27T08:39:04.688298+00:00"
---

# Live Translate

## 出来ること

- READMEによると、音声を認識して翻訳し、翻訳音声を出力するHermes Agentプラグイン兼デスクトップアプリ。双方向翻訳、字幕表示、話者ごとの音声・言語、Zoom・Google Meet・Teams・Discord・OBSでの利用方法を説明している。音声認識・翻訳・音声合成には、内蔵モデル、ローカルサーバー、設定済みのサブスクリプション等を使える。

## 目的・背景

- 会話や通話で、相手の発話を翻訳して音声と字幕で受け取り、自分の返答も相手向けに翻訳する用途を想定。READMEはローカルモデル利用時の処理について、翻訳中にネットワーク通信を行わないと説明している。クラウドモデルや音声を選んだ場合は、セッションのテキストまたは音声が選択先サービスに送られるとしている。

## 依存関係

- Hermes Agentプラグインとして導入できる。README記載の構成では、Apple SiliconでMLX系モデル、NVIDIA環境でCUDA対応モデル、その他の環境でCPUモデルを利用する。モデルの実行にはハードウェアに応じた環境構築と約9 GBのモデル取得が必要とREADMEにある。音声デバイスの仮想化や外部サービスの利用条件は選択する環境・モデルによる。

## 実行条件

- READMEはmacOS、Windows、Linux向けのビルドを案内し、Apple Silicon・Intel、Windows x64・ARM64、Linux x64・ARM64を挙げている。Hermesからは `hermes plugins install https://github.com/WestWaters/hermes-live-translator` の後に `hermes translate setup` を実行する手順。デスクトップアプリはGitHub Releasesから導入してSetupを実行する案内がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. README記載のコマンドでプラグインを導入する。2. `hermes translate setup` を実行してエンジンとモデルを準備する。3. Hermesで「Translate this call into Spanish」のように依頼するか、チャットで `/translate Spanish` を実行する。会議音声を入力にする場合、READMEはBlackHole（macOS）、VB-CABLE（Windows）、PipeWire monitor（Linux）を例示し、双方向通話ではLive Translateを会議アプリのマイクとして選ぶ手順を説明している。

## 変更履歴

- 2026-12-27: 初回登録
