---
name: "TinyASR"
genre: "other"
url: "https://huggingface.co/TelegramMessenger/TinyASR"
model: "TelegramMessenger/TinyASR"
license: "gpl-3.0"
downloads: 0
likes: 341
created: "2026-12-17"
updated: "2026-12-23"
flags: ["unverified"]
risk_notes: "モデルカードは日本語モデルを37.0 MiBと記載しています。これは配布サイズの説明であり、個別端末での認識品質や実用性は独立検証していません。アプリへライブラリまたはモデルを組み込んで配布する場合、GPL-3.0-or-laterに基づくソース公開条件を確認してください。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/twryunosuke/status/2137023607025070590"]
fetched_at: "2026-12-27T10:08:00Z"
---

# TinyASR

## 出来ること

- 公式モデルカードによると、TinyASRは複数言語の音声認識を端末内で行うライブラリとINT4量子化モデル群です。ストリーミングで認識結果を更新し、録音が終わった後に文脈全体を使った第2パスを実行できます。句読点・大文字化・単語時刻などの出力機能も記載されています。これらは配布者の説明であり、ここでは個別環境での動作や品質を独立確認していません。

## 目的・背景

- 小さいダウンロード容量で、モバイル・デスクトップ・ブラウザー上の端末内音声認識を提供することを目的に掲げています。公式モデルカードは日本語（漢字・かな）のモデルを37.0 MiBと記載し、ひらがな・カタカナ別の評価行も掲載しています。

## 収録ファイル

- モデルカードには、量子化ランタイムモデル（`models/`）、float32チェックポイント（`checkpoints/float32/`）、学習・ファインチューニング用スクリプト（`train/`）が記載されています。モデルカードからGitHubの公式リポジトリとWebデモへのリンクも案内されています。

## 実行条件

- 公式説明では、モバイル、デスクトップ、WebAssembly対応ブラウザーでの端末内実行を想定しています。ネイティブライブラリのビルド例はRustの`cargo build --release --features c-api`です。具体的なOS別要件や全端末での性能は、モデルカードの記載だけでは確定できません。

対応言語: モデルカードは75言語とスクリプト変種を対象と説明し、日本語（漢字・かな、ひらがな、カタカナ）の評価行を掲載。（出典: https://huggingface.co/TelegramMessenger/TinyASR）
日本語対応: 日本語音声認識モデルあり。モデルカード記載の日本語（漢字＋かな）モデル容量は37.0 MiB。（出典: https://huggingface.co/TelegramMessenger/TinyASR）

## 使い方

- 公式モデルカードの例では、GitHubリポジトリを取得して`cargo build --release --features c-api`を実行し、C APIライブラリをビルドします。モデル単体を取得する例としてHugging Face CLIの`hf download`コマンドも掲載されています。ブラウザーで試す場合はモデルカード記載の公式Webデモが案内されています。

## 変更履歴

- 2026-12-27: 初回登録
