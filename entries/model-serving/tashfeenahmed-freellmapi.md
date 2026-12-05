---
name: "FreeLLMAPI"
genre: "model-serving"
url: "https://github.com/tashfeenahmed/freellmapi"
repo: "tashfeenahmed/freellmapi"
license: "MIT"
stars: 56832
language: "TypeScript"
created: "2026-04-21"
updated: "2026-11-22"
forks: 8111
open_issues: 59
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 29952
archived: false
flags: ["unverified"]
risk_notes: "月間トークン量、プロバイダー数、モデル数、無料枠の実効性はREADMEの説明であり、独立した確認はしていない。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/mingzi206/status/2119666417910112282"]
fetched_at: "2026-11-23T06:21:14.405766+00:00"
---

# FreeLLMAPI

> 出典の確認日時: 2026-11-23 06:20 UTC ～ 2026-11-23 06:21 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEによると、複数プロバイダーの無料枠と、利用者が追加するOpenAI互換のチャット・埋め込み・画像・音声エンドポイントを、単一の `/v1` APIの背後にまとめる。プロジェクトは、利用可能なモデルへのルーティング、レート制限時の次プロバイダーへの切り替え、キーごとの利用量追跡を説明している。

## 目的・背景

- プロジェクトは、複数のプロバイダーやレート制限を個別に扱う手間を減らし、OpenAI互換の単一エンドポイントから利用する目的を掲げている。README記載のプロバイダー数、モデル数、トークン量はプロジェクト側の主張。

## 依存関係

- READMEには、プロバイダーのAPIキーと、任意でチャット・埋め込み・画像・音声用のOpenAI互換エンドポイントを追加できるとある。具体的な必須依存関係は、確認できたREADME記載範囲からは特定できない。

## 実行条件

- READMEはローカルサーバーを起動し、OpenAIクライアントの接続先をそのエンドポイントに向ける方式を説明している。Dockerによるセルフホスト手順へのリンクもある。具体的な実行環境要件は確認できた記載範囲からは特定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: READMEの表示言語には日本語版READMEへのリンクがある。これはREADMEの翻訳の存在を示すもので、モデル機能の日本語入出力対応は確認できない。（出典: https://github.com/tashfeenahmed/freellmapi）

## 最短手順

- READMEの例では、`npx freellmapi setup-claude --url [nonpublic URL omitted] --api-key <unified-key>` でClaude Codeの設定を行う。例のURLは提供された資料で伏せられているため、ここでは補完しない。

## 変更履歴

- 2026-12-05: 初回登録
