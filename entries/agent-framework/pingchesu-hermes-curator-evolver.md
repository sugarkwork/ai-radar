---
name: "Hermes Curator Evolver"
genre: "agent-framework"
url: "https://github.com/pingchesu/hermes-curator-evolver"
repo: "pingchesu/hermes-curator-evolver"
license: "MIT"
language: "Python"
created: "2026-05-03"
updated: "2026-10-03"
commit_cadence: "stale"
archived: false
flags: ["unverified"]
risk_notes: "動作や効果はREADMEの作者説明に基づき、独立した実機検証はしていません。READMEが説明するWindowsでのパス探索と、Linux/macOSでのスケジューラー設定以外のWindows実行条件は不明です。"
stars: 48
forks: 6
open_issues: 3
size_kb: 164
commits_30d: 0
commits_90d: 2
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/GitTrend0x/status/2138485385965547806"]
fetched_at: "2026-12-31T18:51:34.688158+00:00"
---

# Hermes Curator Evolver

## 出来ること

- Hermesのセッション由来の証拠をローカルSQLiteのレビューキューに取り込み、候補を memory、skill_update、skill_new、replay_benchmark、ignore に分類できます。READMEによると、この処理自体はHermesのメモリやスキルを書き換えず、自動適用も有効化しません。auto-run --variants N では最大4つの決定的な更新案を比較する手順も示されています。

## 目的・背景

- 実作業から得た証拠を使ってHermesスキルの保守候補を作り、更新前に人が確認できるようにするプラグインです。READMEは、既定経路をローカル処理・モデル不要・可逆的と説明しています。

## 依存関係

- READMEにはPython 3.11以上とSQLiteの記載があります。導入例はHermesのプラグイン機構とuvを使います。意味検索・再ランキングは任意のsemantic extrasと明示的な --semantic 指定が必要とされています。

## 実行条件

- READMEにはLinuxのsystemd user timerとmacOSのLaunchAgentによるスケジュール設定が記載されています。WindowsではHermesのホームを %LOCALAPPDATA%\hermes として探索すると説明されていますが、Windowsでのスケジューラー設定方法はこのREADME抜粋から確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の導入例は `hermes plugins install pingchesu/hermes-curator-evolver --enable`、`uv pip install --python ~/.hermes/hermes-agent/venv/bin/python -e ~/.hermes/plugins/curator-evolver`、`hermes-curator-evolver bootstrap` です。セッション証拠の候補化例は `hermes-curator-evolver candidates-mine --input-jsonl redacted-evidence.jsonl --queue-db curator-review.sqlite`、一覧表示は `hermes-curator-evolver candidates-list --queue-db curator-review.sqlite --status pending --format json` です。

## 変更履歴

- 2026-12-31: 初回登録
