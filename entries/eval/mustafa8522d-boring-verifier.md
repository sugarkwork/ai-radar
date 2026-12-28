---
name: "Boring Verifier"
genre: "eval"
url: "https://github.com/Mustafa8522d/boring-verifier"
repo: "Mustafa8522d/boring-verifier"
license: "MIT"
stars: 1
language: "Python"
created: "2026-12-24"
updated: "2026-12-26"
forks: 0
open_issues: 0
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 9
size_kb: 197
archived: false
flags: ["unverified"]
risk_notes: "README記載の手順・機能は独立に実行確認していません。投稿のデモ内容も、この候補ではREADME記載以上の独立した検証はしていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/CY160909/status/2137443533283807416"]
fetched_at: "2026-12-28T22:45:36.455211+00:00"
---

# Boring Verifier

## 出来ること

- READMEによると、Agentの完了主張をファイル、Git変更、再実行したテストの証拠と照合し、主張ごとに判定するツールです。Python CLIでは、前後のunittestスナップショットを比較してテストの追加・削除・変更を報告します。READMEの例では、失敗テストが削除された場合も件数だけで判断せず、判定をNOT PROVEDとしています。

## 目的・背景

- READMEは、作業をしたAgent自身に成果判定を任せず、最初の依頼と納品物の証拠を照合する用途を説明しています。テスト件数だけでは意図したテストが実行された証明にならない点も記載されています。

## 依存関係

- READMEでは、単体のPython CLIはPython 3.9以上・標準ライブラリのみで動作するとされています。Git履歴との比較にはGitが必要で、テストスイートの実行には対象プロジェクトのテストランナーが必要です。

## 実行条件

- READMEの比較例は、対象プロジェクトのルートから `python -I -B scripts/verify.py --root ./after compare --before ./before` を実行します。テスト実行はプロジェクトコードを実行者の権限で動かすため、READMEは信頼できるプロジェクトとインタープリターのみを使うよう案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のデモはリポジトリルートで `python -B examples/demo.py` を実行します。CLI単体の例は `python -I -B scripts/verify.py --root . file SKILL.md contains "name: boring-verifier"` です。Agent Skillとしては、README記載の各Agent用ディレクトリへ配置し、Agentごとの呼び出し名を使います。

## 変更履歴

- 2026-12-28: 初回登録
