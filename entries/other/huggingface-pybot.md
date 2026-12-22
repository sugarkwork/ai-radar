---
name: "PyBot"
genre: "other"
url: "https://github.com/huggingface/pybot"
repo: "huggingface/pybot"
stars: 1353
forks: 153
open_issues: 17
size_kb: 18720
language: "Python"
created: "2026-11-12"
updated: "2026-11-16"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 21
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2122526411990688247"]
fetched_at: "2026-12-22T13:17:19.253618+00:00"
---

# PyBot

## 出来ること

- Pythonの条件分岐、正規表現、検索テーブルで応答するチャットボット。会話履歴の保持、単発質問、標準入力からの質問、応答生成モジュールの表示に対応するとREADMEは説明している。

## 目的・背景

- 多数のエージェントにルールを作成させ、学習済み重みを使わないチャットボットの応答性能を探る実験。著者はSmolTalkBenchでLLM判定による勝率が0%から26%に上昇したと報告している。独立実測は未確認。

## 依存関係

- READMEによるとPython 3.8以上。追加パッケージやモデルのダウンロードは不要。

## 実行条件

- Python 3.8以上。OS固有の要件はREADMEに明記されていない。Apache License 2.0。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `git clone https://github.com/huggingface/pybot` → `cd pybot` → `python -m pybot`。終了は `/exit`、会話の初期化は `/reset`。単発質問は `python -m pybot -p "Why do onions make you cry?"`。

## 変更履歴

- 2026-12-22: 初回登録
