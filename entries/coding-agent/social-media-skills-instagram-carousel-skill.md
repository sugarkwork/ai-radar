---
name: "Instagram Carousel Skill"
genre: "coding-agent"
url: "https://github.com/social-media-skills/instagram-carousel-skill"
repo: "social-media-skills/instagram-carousel-skill"
license: "MIT"
stars: 37
language: "Python"
created: "2026-10-28"
updated: "2026-11-11"
forks: 11
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 2726
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/itsak1to/status/2132616692366704759"]
fetched_at: "2026-12-26T17:42:58.135101+00:00"
---

# Instagram Carousel Skill

## 出来ること

- READMEによると、エージェントがブランド情報をもとにInstagramカルーセルの形式選択、表紙案10件とスライド本文・キャプション・代替テキストの作成を行い、内容の誠実性チェック後にレンダリングと確認を支援する。投稿は利用者の承認後にWoopSocial経由で行うと説明されている。レンダラー単体ではJSON仕様からスライド画像を生成できる。

## 目的・背景

- Instagramで保存・共有されるカルーセルの企画から制作、投稿準備までをエージェントのスキルとしてまとめ、ローカルのPythonレンダラーで画像を作成することを目的としている。

## 依存関係

- レンダリングにはPython 3.8以上とPillowが必要。OpenCVは任意で、テキストが顔に重なる場合の警告を追加するとREADMEに記載。

## 実行条件

- READMEの手順では`npx skills add social-media-skills/instagram-carousel-skill`でエージェント向けスキルを追加できる。レンダラーは`python3 scripts/render_carousel.py carousel.json --out carousel/`で実行する。投稿機能にはWoopSocial連携が必要と説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. README記載の方法で対象エージェントへスキルを追加する。2. JSON仕様にテーマとスライド内容を記述する。3. `python3 scripts/render_carousel.py carousel.json --out carousel/`を実行する。4. 出力された画像とコンタクトシートを確認する。投稿する場合はWoopSocial連携後、エージェントに表示される内容を確認して承認する。

## 変更履歴

- 2026-12-26: 初回登録
