---
name: "HiAPI Brand Kit"
genre: "coding-agent"
url: "https://github.com/HiAPIAI/hiapi-brand-kit-skill"
flags: ["unverified"]
risk_notes: "モックアップ生成はHiAPIの有料API呼び出し。README記載の単価は執筆時点の値で、現在の料金は未確認。 GitHub APIでライセンスを確認できていません。"
repo: "HiAPIAI/hiapi-brand-kit-skill"
stars: 1
forks: 0
open_issues: 0
size_kb: 2274
language: "JavaScript"
created: "2026-10-06"
updated: "2026-12-02"
archived: false
license: "unknown"
commits_30d: 1
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/CY160909/status/2123969396586741815"]
fetched_at: "2026-12-26T07:22:56.368414+00:00"
---

# HiAPI Brand Kit

## 出来ること

- 事業紹介から、編集可能なSVGロゴ一式（PNGも出力）、ブランド情報をまとめたbrand.json、ロゴを使ったモックアップ、ブランドブックHTMLを生成する。READMEは、エージェントがロゴをSVGで描き、HiAPI上の画像モデルがそのレンダリング画像を基にモックアップを作る構成と説明している。

## 目的・背景

- READMEによると、画像モデルにロゴ自体を描かせる方式で起きる綴り間違いや画像ごとのロゴ変化を避けるため、ロゴ作成とモックアップ生成を分けている。効果はREADMEの説明であり、独立した検証結果ではない。

## 依存関係

- インストールにはnpxとGitHubリポジトリが必要。モックアップ生成にはHiAPI APIキーが必要で、API呼び出し料金が発生する。Claude Code、Codexなどのコーディングエージェント向けとREADMEに記載。

## 実行条件

- READMEの手順は `npx -y github:HiAPIAI/hiapi-brand-kit-skill -y` でインストールし、`HIAPI_API_KEY` を設定してエージェントに依頼するもの。README記載のモックアップ料金は1K画像あたり1枚$0.025（執筆時点）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. README記載のnpxコマンドでインストールする。2. HiAPIでAPIキーを用意し、`HIAPI_API_KEY` に設定する。3. エージェントへブランドの依頼を入力する。費用を先に確認する場合はREADME記載の `--dry-run` を使う。

## 変更履歴

- 2026-12-26: 初回登録
