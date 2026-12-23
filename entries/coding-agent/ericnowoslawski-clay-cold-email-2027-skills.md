---
name: "Cold Email 2027 — Clay GTM Skill Pack"
genre: "coding-agent"
url: "https://github.com/ericnowoslawski-clay/cold-email-2027-skills"
repo: "ericnowoslawski-clay/cold-email-2027-skills"
license: "MIT"
stars: 19
language: "Python"
created: "2026-12-21"
updated: "2026-12-21"
forks: 3
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 189
archived: false
flags: ["low-quality", "unverified"]
risk_notes: "READMEは「0.0% FP」「100% accuracy」「76.6% credit savings」など検証条件が添えられていない効果・精度の数値を掲げている。独立した実測として扱わない。 READMEはwaterfall_sim.pyの「76.6% credit savings」や各Skillの精度・効果を主張していますが、添付READMEだけでは独立した実測や検証条件を確認できません。これらは作者側の記述であり、実用性・再現性は未確認です。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/KOF97AI/status/2135693857182580939"]
fetched_at: "2026-12-23T18:32:20.997934+00:00"
---

# Cold Email 2027 — Clay GTM Skill Pack

## 出来ること

- READMEによると、16個のモジュール型Skill、4つのClayワークフローブループリント、5つのPythonツールを含む。ツールにはCSVリストのHTML監査レポート生成、waterfall費用シミュレーション、ブループリントの検証・dry-run・デプロイなどがある。ChatGPT、Claude Code、Codex CLI、Cursor、Windsurf等での利用方法も記載されている。

## 目的・背景

- B2Bのコールドメール運用に関するClay GTMワークフロー、リードリストの事前確認、メール検証コストのシミュレーション、文面作成・返信振り分けを支援するSkill Packとして説明されている。効果や精度の数値はREADME作者側の主張で、独立検証は確認できていない。

## 依存関係

- READMEは5つのPythonツールについてPython標準ライブラリのみを使い、pip install不要と説明している。ClayへのデプロイにはCLAY_API_KEYが必要と記載されている。

## 実行条件

- READMEにはmacOS/Linux向けのbashインストールコマンドとWindows PowerShell向けコマンドが掲載されている。Pythonツールの例はpython3で実行する。Clayワークフローをデプロイする手順にはClay CLIとCLAY_API_KEYが必要とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ローカルのリスト監査とシミュレーションは、README例の `python3 scripts/preflight.py tests/dirty_sample.csv -o /tmp/ready.csv -q /tmp/seg.csv --html /tmp/audit.html` および `python3 scripts/waterfall_sim.py --leads 10000 --compare` で実行する。ブループリントは `python3 scripts/deploy_blueprint.py blueprints/01-cheapest-first-email-waterfall.json --dry-run` でオフライン検証またはコマンド確認ができる。実デプロイ例はClay APIキーを要求する。

## 変更履歴

- 2026-12-23: 初回登録
