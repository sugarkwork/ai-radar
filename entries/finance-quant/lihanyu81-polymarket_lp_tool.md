---
name: "Polymarket LP Tool"
genre: "finance-quant"
url: "https://github.com/lihanyu81/polymarket_lp_tool"
repo: "lihanyu81/polymarket_lp_tool"
license: "unknown"
stars: 646
language: "Python"
created: "2026-04-01"
updated: "2026-05-06"
forks: 113
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 593
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿文は自動取引・自動マーケットメイクを連想させるが、対象リポジトリのREADMEはPython版が新規注文を作成しないと明記し、さらに自動マーケットメイカーではないと説明している。 READMEはPython版について「新規注文を作成しない」「自動マーケットメイカーではない」と説明している。投稿文の自動取引・自動マーケットメイクを想起させる説明とは範囲が異なる。Rust版はREADMEで実験中とされ、実用性や再現性は独立確認していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Co1n99/status/2132876085755097219"]
fetched_at: "2026-12-26T09:16:02.482014+00:00"
---

# Polymarket LP Tool

## 出来ること

- READMEによると、Python版はPolymarketで手動作成した未約定注文を監視し、注文板と流動性報酬の半幅 δ に基づく簡易ルールで、注文の維持・取消・同量での価格変更を行う。新規注文は作成しない。粗いtickと細かいtickの調整規則、TelegramやWeb経由のカスタムルールも説明されている。Rust版はWebSocket優先の再実装として記載されているが、実験中。

## 目的・背景

- Polymarketの流動性報酬を意識した注文監視・価格調整の実装例。READMEはPython版を学習参考およびRust版との動作比較用に保持すると説明している。

## 依存関係

- READMEはRust版の構成として tokio、reqwest、tokio-tungstenite、serde、tracing を挙げている。Python版は requirements.txt のインストールを案内しているが、提示されたREADME本文から個々のPython依存パッケージは確認できない。

## 実行条件

- READMEのPython手順はPython仮想環境を作成し、requirements.txtをインストールして run_passive_bot.py を実行するもの。設定には PRIVATE_KEY または POLYMARKET_PRIVATE_KEY と POLYMARKET_FUNDER が必要と説明されている。Rust版はREADMEに cargo run の例があるが、同じREADME内で実験中とされている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Python版はリポジトリ内で `python3 -m venv .venv`、仮想環境の有効化、`pip install -r requirements.txt` を行い、`.env.example` を `.env` にコピーして必要なアカウント設定を記入した後、`./.venv/bin/python run_passive_bot.py` を実行する。READMEはシステムPythonへの直接インストールを避けるよう案内している。

## 変更履歴

- 2026-12-26: 初回登録
