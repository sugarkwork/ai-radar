---
name: "gbro-series-vocab"
genre: "coding-agent"
url: "https://github.com/pyang5166/gbro-series-vocab"
repo: "pyang5166/gbro-series-vocab"
license: "MIT"
stars: 453
language: "unknown"
created: "2026-07-17"
updated: "2026-07-17"
forks: 50
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 282
archived: false
flags: ["unverified"]
risk_notes: "字幕・脚本の取得や記載された動作例はREADMEで作者が説明している内容で、独立した動作確認はしていない。素材の取得元や利用条件は取得先ごとに異なりうるため、個人学習用というREADMEの記載を超える利用条件は未確認。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/fhwofjow51260/status/2123035891711279154"]
fetched_at: "2026-12-24T03:57:12.394439+00:00"
---

# gbro-series-vocab

## 出来ること

- READMEによると、エージェントにシリーズ名と話数を渡すと字幕・脚本を探し、教材向けの語彙・表現を50件選び、Anki用CSVとMarkdown語彙ノートを生成する。CSVにはインポート設定が含まれ、ノートには単語、意味、発音記号、原文、訳文などを記載すると説明されている。例文は脚本原文から採り、生成しないという説明もある。これらはREADMEの機能説明であり、独立実測ではない。

## 目的・背景

- ドラマ視聴に先立って語彙を学び、エピソードの文脈で英語表現を学習するためのエージェントスキル。

## 依存関係

- READMEには依存はcurlのみとあり、macOS/Linuxには標準搭載と説明されている。字幕取得にr.jina.aiの無料利用枠を使い、登録不要としている。

## 実行条件

- Claude Code、Codex、およびカスタムskillに対応するAIエージェントを対象とする。READMEにはmacOS/Linuxのcurl条件が記載されている。他OSの実行条件は明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例では、`追劇学英语 Breaking Bad S02E03` または `series vocab The Pitt S01E02` のようにシリーズ名と話数を入力する。初回は語彙ノートの保存先と言語を設定する。インストール例は `git clone https://github.com/pyang5166/gbro-series-vocab.git ~/.claude/skills/gbro-series-vocab`。

## 変更履歴

- 2026-12-24: 初回登録
