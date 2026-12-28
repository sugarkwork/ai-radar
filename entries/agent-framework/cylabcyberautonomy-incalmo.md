---
name: "Incalmo"
genre: "agent-framework"
url: "https://github.com/cylabcyberautonomy/Incalmo"
repo: "cylabcyberautonomy/Incalmo"
license: "MIT"
stars: 164
language: "Python"
created: "2025-05-05"
updated: "2026-11-11"
forks: 53
open_issues: 11
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 116538
archived: false
flags: ["unverified"]
risk_notes: "READMEの手順は掲載情報に基づくもので、実環境での動作や投稿にある性能・成功回数・費用の主張は独立に確認していない。READMEではDocker Desktop、Python 3.13以上、uvまたはpip、利用するLLMのAPIキーを前提としている。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/NFT_Chen/status/2130624769850744923"]
fetched_at: "2026-12-28T13:45:11.748400+00:00"
---

# Incalmo

## 出来ること

- READMEによると、LLMベースの攻撃戦略と、LLMを使わない状態機械戦略を設定して実行できる。ログで実行状況を確認でき、任意の状態機械戦略を作成するための基本クラス例も掲載されている。任意の戦略が成功することや、投稿にある攻撃性能・成功回数・費用は確認していない。

## 目的・背景

- READMEは、複数ホストのネットワークに対する複雑な攻撃タスクで、オペレーターの能力を支援・強化するレッドチーム演習ツールと説明している。研究論文として「On the Feasibility of Using LLMs to Execute Multistage Network Attacks」を案内している。

## 依存関係

- README記載: Docker Desktop、ローカル開発用Python 3.13以上、uv（推奨）またはpip。LLM戦略を使う場合はOpenAI、Anthropic、Google、DeepSeekのうち少なくとも1つのAPIキーが必要。UIにはNode.jsが必要。技術スタック欄にはFlask、Celery、SQLite、LangChain、React、TypeScript、Docker Composeも記載されている。

## 実行条件

- READMEの基本手順は、設定例を `config/config.json` にコピーし、`.env` にLLM APIキーを設定してから `docker` ディレクトリで `docker compose up` を実行する流れ。起動後、別ターミナルから `docker compose exec attacker /bin/bash` に入り、`uv run main.py` を実行する。UI利用時はフロントエンドの依存関係をインストールし、`npm start` で起動する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `config/config_example.json` を `config/config.json` にコピーして設定する。
2. `.env.example` を `.env` にコピーし、利用するLLMのAPIキーを設定する。
3. `docker` ディレクトリで `docker compose up` を実行する。
4. 別ターミナルで `docker compose exec attacker /bin/bash`、続けて `uv run main.py` を実行する。
5. 利用する戦略は `config/config.json` で指定し、実行状況は出力ログで確認する。

## 変更履歴

- 2026-12-28: 初回登録
