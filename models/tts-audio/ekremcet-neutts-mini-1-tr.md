---
name: "NeuTTS Mini Turkish"
genre: "tts-audio"
url: "https://huggingface.co/ekremcet/neutts-mini-1-tr"
model: "ekremcet/neutts-mini-1-tr"
license: "other"
downloads: 1701
likes: 12
created: "2026-12-24"
updated: "2026-12-25"
flags: ["unverified"]
risk_notes: "ライセンス本文ファイルは取得できず、ページ上の「NeuTTS Open License v1.1」という表記以上の利用条件は未確認です。日本語対応はモデルカードに根拠がなく不明です。性能値やベンチマークは配布者の記載で、独立検証ではありません。"
type: "model"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/ai_hakase_/status/2138056983643127865"]
fetched_at: "2026-12-31T12:16:46.307881+00:00"
---

# NeuTTS Mini Turkish

## 出来ること

- 配布者のモデルカードでは、トルコ語の音声合成、短い参照音声を使ったゼロショット音声クローニング、音声チャンクのストリーミング生成、単語単位のタイムスタンプ出力を案内しています。参照音声と逐語的なトルコ語の書き起こしを add_voice() に渡す例、および infer() で合成する例があります。

## 目的・背景

- NeuTTS Miniをトルコ語向けにファインチューニングしたモデルとして紹介されています。モデルカード記載の構成は約4,700万パラメータで、CPUでのリアルタイム生成を目標としています。これらの構成・性能説明は配布者の記載です。

## 収録ファイル

- 配布ページにはGGUFモデル、FP32 safetensors、デコーダー、音声エンコーダー、サンプル音声、Linux x86_64およびmacOS arm64向けwheelが記載されています。モデルカードでは音声プロファイルを .mtv として保存し、後から再利用する手順も掲載されています。

## 実行条件

- モデルカード記載ではGPU不要のCPU実行に対応し、wheelはLinux x86_64（GLIBC 2.27）またはmacOS arm64向けです。Pythonの neutts v2 wheel と soundfile を使う導入例が掲載されています。実行環境での動作確認はしていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布者の手順では、対応wheelを取得してインストールし、NeuTTSMini("ekremcet/neutts-mini-1-tr", language="tr") を初期化します。5〜8秒程度の参照音声と正確な書き起こしを add_voice() に渡して音声を登録し、infer() で生成します。save_as="my_voice.mtv" を指定して保存し、後続実行で同じ書き起こしとともに .mtv を読み込む例もあります。参照音声の使用には本人の所有または明示的な許可を求める注意がモデルカードにあります。

## 変更履歴

- 2026-12-31: 初回登録
