---
name: "character-3d"
genre: "3d-motion"
url: "https://github.com/CheshireMew/character-3d"
repo: "CheshireMew/character-3d"
license: "MPL-2.0"
stars: 108
language: "Python"
created: "2026-12-23"
updated: "2026-12-23"
forks: 11
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 28993
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/tetumemo/status/2135733472664895512"]
fetched_at: "2026-12-23T19:01:40.426930+00:00"
---

# character-3d

## 出来ること

- READMEでは、Agent Skills対応のAIアシスタントからBlenderを使い、キャラクター立ち絵を編集可能な3Dモデルにするほか、既存モデルの修正、原画との比較、表情や動作の調整、建模資料のPDF化を支援すると説明されています。これらはREADME記載の機能説明で、独立した実機検証結果ではありません。

## 目的・背景

- キャラクターの原画や既存モデルをもとに、AIアシスタントとの対話でBlender上の3Dキャラクター制作・修正を進めるSkillとして案内されています。

## 依存関係

- インストールにはNode.jsが必要です。建模にはPython 3とBlenderが必要とREADMEに記載されています。PDF建模ガイドのみを作成する場合はBlenderを省略でき、PDF関連依存を別途導入するとされています。

## 実行条件

- 画像を確認でき、ローカルファイルの読み書きとコマンド実行ができるAgent Skills対応AIアシスタントを選ぶようREADMEは案内しています。建模にはPython 3とBlenderをインストールしたPCが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.jsのあるPCで端末を開き、`npx skills add CheshireMew/character-3d`を実行して、案内に従いAIアシスタントを選びます。続いて立ち絵を添付し、対話で `$character-3d` を指定して希望する制作内容を伝えます。既存モデルの変更では`.blend`ファイルのパスと変更箇所を伝えます。

## 変更履歴

- 2026-12-23: 初回登録
