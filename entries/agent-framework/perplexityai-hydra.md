---
name: "Hydra"
genre: "agent-framework"
url: "https://github.com/perplexityai/hydra"
repo: "perplexityai/hydra"
license: "Apache-2.0"
stars: 140
language: "Rust"
created: "2026-12-16"
updated: "2026-12-16"
forks: 9
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 245
archived: false
flags: ["unverified"]
risk_notes: "元投稿の「非同期マルチエージェント強化学習」という説明は、確認できたREADME本文では裏付けられない。非同期処理や強化学習の詳細は未確認。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2134213275793473706"]
fetched_at: "2026-12-22T10:07:51.683622+00:00"
---

# Hydra

## 出来ること

- 公式READMEはHydraを、単独またはチームのエージェントが動作し、エージェント同士でメッセージやファイルを共有できる研究システムと説明している。Perplexity APIを使った推論とウェブ検索を有効にできる。

## 目的・背景

- READMEでは研究システムとして紹介されている。元投稿は非同期マルチエージェント強化学習のハーネスとCLIと説明しているが、確認できたREADMEには非同期処理や強化学習の記載がない。

## 依存関係

- READMEに記載されたインストール要件はRust 1.95以上。Perplexity APIで推論とウェブ検索を使うにはAPIキーを設定する。API呼び出しには料金が発生する場合がある。

## 実行条件

- READMEはmacOSまたはLinuxを対象としている。エージェントにローカルコマンドを許可する `--allow-shell` は利用者の権限でコマンドを実行できる。READMEはDockerサンドボックスなど使い捨て環境での実行を推奨している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Rust 1.95以上を用意し、README記載のコマンドでインストールする: `cargo install --locked --git https://github.com/perplexityai/hydra.git hydra-harness`。Perplexity APIを使う場合はAPIキーを環境変数 `PERPLEXITY_API_KEY` に設定する。対話モードは `hydra chat --model perplexity/hydra-1-flash --peers 4 --allow-shell`、単発実行は `hydra run --model perplexity/hydra-1-flash --peers 4 --allow-shell "..."`。READMEはDockerサンドボックスなどでの実行を推奨し、`--allow-shell` がローカルコマンドを利用者の権限で実行できると説明している。

## 変更履歴

- 2026-12-22: 初回登録
