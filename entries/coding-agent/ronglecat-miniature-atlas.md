---
name: "Miniature Atlas"
genre: "coding-agent"
url: "https://github.com/RongleCat/miniature-atlas"
repo: "RongleCat/miniature-atlas"
license: "MIT"
stars: 13
language: "JavaScript"
created: "2026-12-12"
updated: "2026-12-12"
forks: 1
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 7091
archived: false
flags: ["unverified"]
risk_notes: "READMEは、内蔵例の水彩背景画像がGoogle Flow生成と説明している。README記載の機能・手順の独立した実機検証は未実施。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132687090034811178"]
fetched_at: "2026-12-26T10:57:35.714794+00:00"
---

# Miniature Atlas

## 出来ること

- 場所・写真・旅行の記憶をもとに、手で探索できるインタラクティブなジオラマを制作するAgent Skill。READMEによると、連続したルート、日常の動き、触れられる細部、選択によって変化する結末を設計し、平面図とルート根拠のある施設案内にも対応する。オフラインで動く完成例、シーンテンプレート、視覚的な位置合わせツールを同梱。

## 目的・背景

- READMEは、都市・ランドマーク・故郷の記憶を、手でたどれる小さな旅にする用途を説明している。

## 依存関係

- README記載の例の作成・実行にnpm依存関係のインストールは不要。新しい画稿の制作では、ホストが提供する画像機能とユーザー予算に応じてツールを選ぶ。

## 実行条件

- 例のスクリプトにはNode.js 18以降が必要。プロジェクト作成と例の実行はオフラインで可能。生成されたHTMLはブラウザーで開く。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEでは、プロジェクトルートから `node scripts/create.mjs demo ../my-forest`、続けて `node ../my-forest/build.mjs` を実行し、生成された `../my-forest/秋日森林.html` をブラウザーで開く手順を案内している。作成先は新規ディレクトリである必要がある。プロジェクト級Agent Skills対応ツール向けには `git clone --depth 1 https://github.com/RongleCat/miniature-atlas.git .agents/skills/miniature-atlas` による導入手順も記載。

## 変更履歴

- 2026-12-26: 初回登録
