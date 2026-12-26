---
name: "Pi Thinking Steps"
genre: "coding-agent"
url: "https://github.com/rustytensor/pi-thinking-steps"
flags: ["unverified"]
risk_notes: "READMEに記載された機能・効果は作者の説明です。対応するPiの版や必要な実行環境・依存関係は、提示されたREADME本文から確認できません。"
repo: "rustytensor/pi-thinking-steps"
stars: 144
forks: 18
open_issues: 1
size_kb: 2920
language: "TypeScript"
created: "2026-04-19"
updated: "2026-12-01"
archived: false
license: "MIT"
commits_30d: 40
commits_90d: 50
commit_cadence: "daily"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2124397500186374306"]
fetched_at: "2026-12-26T22:41:07.929392+00:00"
---

# Pi Thinking Steps

## 出来ること

- Piのターミナル画面で、モデルが提供する思考テキストをcollapsed／summary／expandedの3モードで表示します。READMEには、セッションの思考ツリーをJSONまたはMarkdownで書き出す操作、記録されたプロンプト・応答・利用可能な思考をPi内で閲覧する操作、返信ごとの入力・出力トークン速度表示も記載されています。思考テキストを提供するかどうかはプロバイダーに依存し、拡張機能から非表示の内容を復元したり、プロバイダーに開示を強制したりはできないとREADMEにあります。

## 目的・背景

- 作者は、Piが公開する生の思考ストリームはターミナルで追いにくいため、元のテキストの意味を変えずに読みやすく構造化する目的で作成したと説明しています。効果に関する記述はREADME上の作者の説明です。

## 依存関係

- READMEはPi向け拡張として説明していますが、提示された本文では必要なPiの版や追加依存パッケージを確認できません。

## 実行条件

- READMEには、互換性のあるターミナルセッションでの表示、永続セッションでの書き出し、POSIX環境でのファイル権限について記載があります。対応OS、必要なPiの版、インストール手順の詳細は提示された本文から確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 読み込み済みのPiセッションで `/thinking-steps` を実行してモードを選びます。モードは `/thinking-steps collapsed`、`/thinking-steps summary`、`/thinking-steps expanded` でも指定できます。書き出しはセッションがアイドル状態のときに `/thinking-steps export json`、`/thinking-steps export markdown`、または `/thinking-steps export both` を実行します。自動保存は既定で無効とREADMEに記載されています。

## 変更履歴

- 2026-12-26: 初回登録
