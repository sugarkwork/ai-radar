---
name: "VoiceBag"
genre: "tts-audio"
url: "https://github.com/Renakoni/VoiceBag"
repo: "Renakoni/VoiceBag"
license: "AGPL-3.0"
stars: 1019
language: "Kotlin"
created: "2026-11-14"
updated: "2026-12-23"
forks: 63
open_issues: 3
commits_30d: 31
commit_cadence: "daily"
commits_90d: 85
size_kb: 19536
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿の現行版1.2.0という記載はREADMEの1.3.1案内と異なる。更新条件も、投稿の「1.2.0は旧版に上書き不可」に対して、READMEは1.2.0未満からの更新時にアンインストールが必要とし、1.2.0〜1.2.5からは上書き可能としている。 元投稿は現行版を1.2.0としていますが、確認したREADMEは1.3.1を案内しています。また、元投稿の「1.2.0は旧版に上書きできない」という説明に対し、READMEでは1.2.0未満からの更新時にアンインストールが必要としています。確認したREADME上の条件は、1.2.0〜1.2.5からは最新APKを既存アプリに上書きしてローカルモデルと音声を保持できる、です。投稿記載のベンチマーク値はこのREADME抜粋では確認できません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/alfred_chaos/status/2125120622808207742"]
fetched_at: "2026-12-27T23:40:32.936192+00:00"
---

# VoiceBag

## 出来ること

- Android端末上で複数の音声合成モデルを使い、音声生成や短い録音からの音声クローンを行うアプリ。モデルごとのランタイムとリソースをアプリ内で個別に導入でき、ストリーミング再生、音声書き出し、ローカルHTTP APIも利用できるとREADMEに記載されています。対応モデルとしてGPT-SoVITS、Ming-TTS 0.5B、Qwen3-TTS-0.6B、VoxCPM 1.5、CosyVoice3、OmniVoice、IndexTTS-2.5が列挙されています。

## 目的・背景

- 音声合成と音声クローンをAndroid端末内で実行するためのワークステーションとして説明されています。READMEは、モデル資材の準備後は端末内で推論し、クラウドやデスクトップGPUを使わない構成としています。作者はSnapdragon向けに最適化したと述べ、MediaTek Dimensity端末では専用機による最適化をしていないと記載しています。

## 依存関係

- モデルごとに推論ブリッジ、ランタイム、モデル資材をアプリ内で導入します。READMEはバックエンドとしてONNX Runtime、ggml、MNNを掲げ、WebGPU、Vulkan、OpenCL、Qualcomm QNNなどの加速経路を記載しています。実際に必要となる資材や対応アクセラレーションはモデルと端末により異なります。

## 実行条件

- 基本条件はAndroid 11以上のARM64端末です。README記載の現行案内はVoiceBag 1.3.1です。VoxCPM 1.5とCosyVoice3はAndroid 12以上、OmniVoiceはAndroid 12以上かつSnapdragon QNN GPUが必要とされています。モデル資材はAPKに同梱せず、アプリ内で個別にダウンロードします。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 音声クローンの場合、Models画面でモデルのコンポーネントを導入し、Voices画面の「Clone voice」からモデルを選択して、3〜10秒の明瞭な音声を追加します。モデルが求める場合は録音の文字起こしも入力し、保存した音声をCreate画面で選んで生成します。モデル別の設定と参照音声の条件はアプリ内のModel guide、生成パラメーターはParameter guideで確認できます。

## 変更履歴

- 2026-12-27: 初回登録
