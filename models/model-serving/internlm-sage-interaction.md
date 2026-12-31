---
name: "Sage-Interaction"
genre: "model-serving"
url: "https://huggingface.co/internlm/Sage-Interaction"
model: "internlm/Sage-Interaction"
license: "apache-2.0"
downloads: 4573
likes: 49
created: "2026-11-23"
updated: "2026-12-03"
flags: ["unverified"]
risk_notes: "機能説明と性能値は配布元・著者による記述で、独立した実機検証ではない。"
type: "model"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/TiagerBao/status/2125885146276728853"]
fetched_at: "2026-12-31T04:25:11.709848+00:00"
---

# Sage-Interaction

## 出来ること

- 配布元は、音声と動画をストリーミング処理しながらリアルタイムに音声応答し、割り込み後の会話継続や、長いタスクをバックエンドへ非同期委譲して結果を会話へ戻す9Bモデルと説明している。これらは著者・配布元の機能説明。

## 目的・背景

- 公式READMEによると、リアルタイムの音声・映像対話と、時間のかかるバックグラウンド処理を組み合わせるためのモデル。MiniCPM-o 4.5を基盤とし、フロントエンドが対話を続けながらバックエンドで長時間タスクを処理する構成を示している。

## 収録ファイル

- Hugging Faceのモデル配布ページから重みを取得できる。公式READMEはモデル重みのほか、リアルタイム音声デモ、SFTコードの公開を案内している。

## 実行条件

- 公式README記載の音声デモ要件はLinux、BF16対応NVIDIA GPU、Python 3.12、CUDA 12.8。依存関係としてrequirements.txtとflash-attn 2.8.3の導入が示されている。タスク委譲には /models、/chat/completions、構造化JSON出力に対応するバックエンドAPIが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEの手順は、公式GitHubリポジトリをcloneしてdemoディレクトリへ移動し、Python 3.12仮想環境を作成、依存関係とflash-attn 2.8.3を導入して環境準備スクリプトを実行する。続いてHugging Faceからモデルをダウンロードし、config.example.jsonをconfig.local.jsonへコピーしてバックエンドURL・モデルIDを設定、start_demo.shを起動する。デモ準備完了後、localhost:18080を開いてマイクへのアクセスを許可する。

## 変更履歴

- 2026-12-31: 初回登録
