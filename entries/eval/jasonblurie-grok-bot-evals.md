---
name: "grok-bot-evals"
genre: "eval"
url: "https://github.com/jasonblurie/grok-bot-evals"
flags: ["unverified"]
risk_notes: "READMEの結果は、意図的に難しい既知の失敗例を集めたケースに対する評価で、一般的な精度や本番環境での性能を示すものではない。また、2026-12-06の結果は25件を独立したチャットで実行したものではないとREADMEに記載されている。"
repo: "jasonblurie/grok-bot-evals"
stars: 1
forks: 1
open_issues: 0
size_kb: 49
language: "Python"
created: "2026-12-06"
updated: "2026-12-06"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Bober_smart/status/2136183482946904393"]
fetched_at: "2026-12-24T20:32:54.401499+00:00"
---

# grok-bot-evals

## 出来ること

- Grok Botのルーチンを、実際の過去事例、PASS/FAIL形式の採点基準、保留ケースを使って評価する方法とサンプルを提供する。変更を一度に一つにして、変更前後のケース・保留ケースの得点を比較する構成。

## 目的・背景

- ワインツアー会社の予約問い合わせメールを監視するボットで起きた失敗をケース化し、プロンプトのルール変更を評価した例。READMEでは、既知の失敗を意図的に含めたケースのため、ベースラインの52%は全般的な精度ではないと説明している。

## 依存関係

- READMEにPython 3での採点スクリプト実行例がある。その他の依存関係はREADMEに記載されていない。

## 実行条件

- ケースごとに新しいチャットを使い、ボットにはrun-prompt.mdと対象ケースのinput.mdだけを渡す手順。回答をgrader.mdで採点し、結果CSVをscore.pyで集計する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. run-prompt.mdのルールを評価したい版にする。2. 各ケースのinput.mdを新しいチャットで実行し、回答を保存する。3. grader.mdとexpected.mdを使って採点し、結果CSVに記録する。4. `python3 score.py results/<日付>.csv`で集計する。保留ケースは通常ケースで変更の効果を確認した後に評価する。

## 変更履歴

- 2026-12-24: 初回登録
