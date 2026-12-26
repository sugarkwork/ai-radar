---
name: "Inference optimization playbook"
genre: "model-serving"
url: "https://github.com/alesha-pro/inference-optimization-playbook"
repo: "alesha-pro/inference-optimization-playbook"
license: "MIT"
stars: 205
language: "Python"
created: "2026-11-20"
updated: "2026-12-07"
forks: 35
open_issues: 4
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 8
size_kb: 290
archived: false
flags: ["unverified"]
risk_notes: "README記載の速度・品質結果は作者による測定報告で、独立検証は未確認。結果はモデル、GPU構成、エンジン、量子化、ワークロード等の条件に依存する。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/growaiskills/status/2124374315655143561"]
fetched_at: "2026-12-26T20:52:09.961066+00:00"
---

# Inference optimization playbook

## 出来ること

- 消費者向けGPUでLLM推論を調整するための、148件の仮説を8つのモデルケースにわたって記録したプレイブック。各仮説に判定、測定値、条件、理由、再検討の目安があり、モデルや症状、実行条件に合わせて参照できる。READMEにはRTX 3090を1〜4枚使った例や、prefill・decode、CPUオフロード、複数GPU、量子化、投機的デコード等の事例がある。

## 目的・背景

- 作者の実験ノートを、ローカル推論を調整する人とコーディングエージェント向けの読み取り専用リファレンスとして公開。READMEは、結果がモデルや同じマシン上でも変わり、配置・ハードウェア・ワークロード条件に合う結果を参照すべきだと説明している。

## 依存関係

- READMEはリポジトリをスキルディレクトリとして使えると説明し、内容はMarkdownと標準ライブラリだけを使うPythonスクリプト2本としている。

## 実行条件

- READMEに記載された測定環境はRTX 3090（各24 GB）1〜4枚。モデルケースにはRAMへのexpert offloadやVRAM内に収まるモデル・量子化が含まれる。付属ツールは入力に基づいてルーティング、キャッシュ挙動、token timeを推定するもので、throughput測定には使用中の推論エンジンのbenchmarkまたはsession replayを使うよう案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEの「Start」から状況カードを作り、環境と症状に対応するタグを整理する。2. `playbook/00-start-here.md`、`ledger/hypotheses.md`、`cases/`から該当条件の事例と仮説を探す。3. `protocol/experiment-rules.md`と`protocol/new-model-checklist.md`を参照して実験条件を定める。4. 実測throughputは利用する推論エンジンのbenchmarkまたはsession replayで確認する。README記載の作者の測定結果は、各自の環境での再現を保証しない。

## 変更履歴

- 2026-12-26: 初回登録
