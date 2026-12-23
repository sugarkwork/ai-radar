---
name: "Decision Arena"
genre: "eval"
url: "https://github.com/MatinSenPai/decision-arena"
repo: "MatinSenPai/decision-arena"
license: "MIT"
language: "TypeScript"
stars: 11
created: "2026-12-04"
updated: "2026-12-04"
forks: 0
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 1003
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/GitTrend0x/status/2133917926897897473"]
fetched_at: "2026-12-23T11:52:57.003272+00:00"
---

# Decision Arena

## 出来ること

- 質問セットを作成・インポートし、意思決定モデルとLLMの正答率、レイテンシ、費用を比較できる。結果はMarkdownまたはJSONで取り出せる。

## 目的・背景

- 作者は、独自データでモデルの精度・速度・費用を比較する用途を説明している。正答率は正解キーとの一致率で、失敗したリクエストは不正解に数える。レイテンシには利用者のネットワーク時間を含む。費用は提供元の報告額、または設定した単価とトークン数から算出する。異なる通貨は合算しない。実用上の再現性は未確認。

## 依存関係

- READMEではNode.js 24.2以上が必要とされる。実行時の依存パッケージ、ビルド、データベースは不要と説明されている。型チェック用の開発依存はnpm installで導入する。

## 実行条件

- ローカルWebアプリとして起動する。外部モデルには対応するプロバイダーの設定とAPIキーが必要。READMEではOllamaとLM Studioはローカル利用でキー不要とされる。付属のオフラインデモ2モデルは固定の模擬回答を返す。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Node.js 24.2以上を用意する。
2. `git clone https://github.com/MatinSenPai/decision-arena`、`cd decision-arena`、`npm start` を実行する。
3. ブラウザーでModelsからモデルを追加し、Questionsで質問を作成またはインポートする。
4. Startで評価を開始し、ランキングを確認する。まずは付属デモで画面を確認できる。

## 変更履歴

- 2026-12-23: 初回登録
