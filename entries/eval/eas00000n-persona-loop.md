---
name: "persona-loop"
genre: "eval"
url: "https://github.com/Eas00000n/persona-loop"
repo: "Eas00000n/persona-loop"
license: "MIT"
stars: 196
language: "Python"
created: "2026-12-06"
updated: "2026-12-07"
forks: 22
open_issues: 0
commits_30d: 14
commit_cadence: "weekly"
commits_90d: 14
size_kb: 1121
archived: false
flags: ["unverified"]
risk_notes: "評価例は作者がREADMEで報告した結果で、モデル reviewer による判定を含み、README記載の実行では真人による評価はありません。例は一つのモデル・役割・言語に限られ、汎化や実用上の効果は独立確認されていません。Claude CodeとCodex以外の対応環境は実測されていないとREADMEに記載されています。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/TheArthiAI/status/2130961882559439317"]
fetched_at: "2026-12-28T02:49:35.337193+00:00"
---

# persona-loop

## 出来ること

- 人設を使った応答を多数生成し、人設を見ない reviewer agent に盲検評価させ、評価結果をもとに人設を反復修正する。新規シナリオを各ラウンドに含め、途中と最終段階で人による盲検比較を行う手順もREADMEに記載。Python標準ライブラリだけで動かす個別スクリプトも掲載されている。

## 目的・背景

- 作者は、定型的な口癖や不自然な応答の傾向は人設文だけから判断しにくく、多数の応答例を並べて評価する必要があるとしている。READMEの実行例ではモデル reviewer の評価に限界があること、評価基準の変更や既出シナリオへの過適合にも注意を促している。

## 依存関係

- READMEによると、単体スクリプトはPython標準ライブラリのみを使用。agent skillとして使う場合は、役割の応答を生成するモデルのAPIと、reviewer agentを実行する環境が必要。生成モデル用にPERSONA_BASE_URL、PERSONA_MODEL、PERSONA_API_KEYを指定する手順がある。

## 実行条件

- READMEはClaude CodeとCodexでの使用を記載し、Gemini CLI、Cursor、OpenCode、Copilot CLIは各ツールのディレクトリ仕様に合わせて記述したが未実測としている。Pythonスクリプト単体での実行例も掲載。READMEにある評価例は一つのモデル・役割・言語で、三往復以内の対話に限られる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: agentに「安装这个 skill：https://github.com/Eas00000n/persona-loop ，照仓库里的 INSTALL.md 做」と依頼してskillを導入し、新しい会話で調整したい人設を渡す。API利用時はPERSONA_BASE_URL、PERSONA_MODEL、PERSONA_API_KEYを環境変数に設定する。スクリプト単体ではシナリオ生成、応答生成、lint、レビュー分割、レビュー統合を順に実行する例がREADMEにある。

## 変更履歴

- 2026-12-28: 初回登録
