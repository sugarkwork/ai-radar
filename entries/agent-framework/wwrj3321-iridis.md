---
name: "IRIDIS"
genre: "agent-framework"
url: "https://github.com/WWRJ3321/IRIDIS"
repo: "WWRJ3321/IRIDIS"
license: "Apache-2.0"
stars: 345
language: "Kotlin"
created: "2026-10-19"
updated: "2026-12-31"
forks: 32
open_issues: 9
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 299974
archived: false
flags: ["unverified"]
risk_notes: "READMEは全機種での動作を検証していないと明記しており、NPU利用など一部機能の対応は端末依存。日本語は界面言語として記載されているが、各AI機能の入出力言語対応はREADMEから確認できない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/crazyMLguy/status/2137694885973307480"]
fetched_at: "2027-01-01T09:45:07.230833+00:00"
---

# IRIDIS

## 出来ること

- READMEによると、Android端末上でローカルAIチャット、ファイル操作やMCP呼び出しに対応するエージェント、画像生成、音声・翻訳、記憶・知識ベース、OpenAI/Ollama互換のLAN APIを利用できる。画像生成はSD1.5、SDXL、SD3.5、FLUXとLoRAに対応すると説明されている。

## 目的・背景

- READMEは「一站式安卓本地 AI」と説明し、チャット、エージェント、画像生成、音声、翻訳をスマートフォン上で扱うアプリとしている。会話・記憶・ファイルは端末内に保存すると記載。

## 依存関係

- 実行時のモデルエンジンとして llama.cpp、MNN、LiteRT-LM、GenieXを挙げる。モデル形式はエンジンによりGGUF、MNNモデルフォルダー、.litertlm。LiteRTのNPU利用にはアプリ内で同意後にQNNランタイムを取得する必要があり、GenieXもランタイムをアプリ内で取得する。

## 実行条件

- Android 12以降、arm64が必要。READMEはSnapdragon 8 Gen 1以降を推奨し、4B以上のモデルには12GBメモリを推奨。ビルドにはJDK 17、Android SDK 36、NDK r30、CMakeが記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHub ReleasesからAPKをインストールする。2. ホーム画面のモデルメニューから「モデルと読み込み」→「モデルをダウンロード」を開き、推奨一覧・オンライン検索・ファイル取り込みのいずれかでモデルを用意する。3. チャットを開始し、必要に応じて「エージェント」またはサイドバーの「AIツールボックス」を使う。

## 変更履歴

- 2027-01-01: 初回登録
