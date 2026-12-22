---
name: "JFinBench"
genre: "eval"
url: "https://github.com/SakanaAI/JFinBench"
repo: "SakanaAI/JFinBench"
license: "Apache-2.0"
stars: 6
language: "Python"
created: "2026-10-17"
updated: "2026-11-16"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 628
archived: false
flags: ["unverified"]
risk_notes: "Hugging Face上のデータセットは利用条件への同意とログインが必要。試験問題・解答・画像は各出版社に権利があり、データセットおよび生成タスクの再配布は禁止とREADMEに記載されています。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/SakanaAILabs/status/2122251724564070518"]
fetched_at: "2026-12-21T19:11:01.081772+00:00"
---

# JFinBench

## 出来ること

- 2026年版の日本の金融資格試験6種から作成した321問でLLMを評価できます。選択式、計算問題、解答用紙形式、論述、画像依存問題を含みます。ツールなしの評価コード、シェルとインターネットを使う評価設定、試験PDFからデータセットを構築するパイプラインが含まれます。

## 目的・背景

- READMEでは、最新の試験問題を使い続けてデータ汚染を抑えることを目的に、試験版ごとに更新できるベンチマークとして説明されています。構築ではVLMによるPDFの文字起こし、コーディングエージェントによる試験別コード作成、人間による全例の原本照合とフィードバックを行うとしています。評価結果や効果はREADME記載のプロジェクト報告です。

## 依存関係

- データ構築は `uv sync --extra construction` で依存関係を同期します。ツール利用評価は Harbor 0.24.0、Docker実行環境を使う手順が示されています。評価にはモデル提供元のAPIキーと、READMEの例では採点用GPT-5.1へのアクセスが必要です。

## 実行条件

- Hugging Faceのデータセットを使うには利用条件への同意と `hf auth login` が必要です。配布されない問題・解答は出版社のPDFから再構築します。READMEは、データディレクトリ `data/` に試験本文が含まれるため再配布しないよう記載しています。コードはApache License 2.0、試験問題・解答・画像は出版社に帰属し、データセットの利用条件はデータセットカードを参照する必要があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- データを再構築する場合は、README記載の順に `uv sync --extra construction`、Hugging Faceの条件同意と `hf auth login`、`construction/scripts/download_sources.py` による各出版社PDFの取得、`uv run python recipes/rebuild.py` を実行します。評価のみの場合、READMEの例ではAPIキーを設定し、`uv run python eval/no_tools.py --model openai/gpt-6-astra --reasoning-effort max --provider openai --runs 3` を実行します。実際の評価・構築はこの確認では行っていません。

## 変更履歴

- 2026-12-22: 初回登録
