---
name: "loom-skills"
genre: "coding-agent"
url: "https://github.com/loom-fun/loom-skills"
repo: "loom-fun/loom-skills"
license: "MIT"
stars: 80
language: "Python"
created: "2026-10-27"
updated: "2026-12-16"
forks: 17
open_issues: 140
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 170461
archived: false
flags: ["unverified"]
risk_notes: "READMEは50超のモデルカードがllama.cppのベースラインを改善したと述べていますが、その性能主張は独立に確認していません。記載の手順の実用性・再現性も未確認です。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/ai_hakase_/status/2121710769863557374"]
fetched_at: "2026-12-16T14:46:02.044531+00:00"
---

# loom-skills

## 出来ること

- READMEによると、Claude Code、Codex、Pi向けのエージェントスキル集です。モデルのLoomへの移植、最適化、ベンチマーク、検証、ローカルサーバーの実行とレポート作成などを支援すると説明されています。

## 目的・背景

- READMEは、モデルプログラムのサポートや最適化を推論サーバーの外部に置き、作成・最適化・共有できるようにするAMD Loomの仕組みを説明しています。loom-skillsは、AMD Strix Halo GPU向けにモデルプログラムを作成・提供するためのエージェント用スキルとして紹介されています。

## 依存関係

- README記載の基本要件はPython 3.12以上、venv、gitです。Loom SDKはPyPIのhrx-loomを使用します。skills CLIで導入する場合はNode.jsが必要です。

## 実行条件

- README記載ではLinuxまたはWindows 11（Git Bash）とAMD GPU（ROCmクラス）が必要で、開発環境はgfx1151です。NPU経路にはXDNAデバイスが必要です。SDKの要件としてLinuxはglibc 2.39以上、またはWindows 11と記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CodexまたはPiでは、skills CLIを使い `npx skills add loom-fun/loom-skills --skill '*'` を実行します。Node.jsを使わない場合は、リポジトリをcloneして `python3 scripts/install_skills.py`（Windows PowerShellでは `python scripts/install_skills.py`）を実行する方法がREADMEにあります。導入後、たとえば対象モデルをloom-serveで動かし最適化してllama.cppとの性能を報告するようエージェントに依頼できます。これらはREADME記載の手順であり、実行確認済みではありません。

## 変更履歴

- 2026-12-16: 初回登録
