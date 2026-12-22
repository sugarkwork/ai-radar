---
name: "Guizang Social Card Skill"
genre: "coding-agent"
url: "https://github.com/op7418/guizang-social-card-skill"
repo: "op7418/guizang-social-card-skill"
stars: 8604
forks: 637
open_issues: 17
size_kb: 1900
language: "HTML"
created: "2026-05-27"
updated: "2026-10-30"
archived: false
license: "AGPL-3.0"
commits_30d: 0
commits_90d: 6
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/0xclayo/status/2134348344268914872"]
fetched_at: "2026-12-21T18:23:48.218532+00:00"
---

# Guizang Social Card Skill

## 出来ること

- 公式READMEは、記事・文案・スクリーンショット・製品メモ・字幕・写真・ユーザー動画から、小紅書向け画像カード、Live Photo動的カード、WeChat公式アカウント向け21:9と1:1のカバーを生成するエージェントスキルとして説明している。EditorialとSwissの2種類のビジュアルシステム、複数のレイアウトやテーマ、画像素材の取り込み、HTMLからPNGへのレンダリング、Live Photo用のJPG・MOV・.pvt出力などもREADME記載の機能。実際の出力品質やプラットフォーム上での動作は独立検証していない。

## 目的・背景

- READMEによると、横長のスライド資料ではなく、静的な情報カードや短い動画を使った動的カードを作るためのスキル。画像カードは記事や説明内容の分割、Live Photoはユーザー提供動画の短い部分をカードのレイアウトに組み込む用途として説明されている。

## 依存関係

- README記載では、レンダリングにNode.jsとPlaywrightを使用し、画像素材の取得にはUnsplash、Pexels、Flickr CC、Wallhavenなどを利用できる。利用環境ごとの必要バージョンや導入条件の詳細は、ここで確認できたREADME本文には示されていない。

## 実行条件

- READMEはClaude Code、Codexを対応環境として挙げ、Cursorなどのローカルエージェントではファイルの読み書きとshell実行が必要としている。通常のチャットボットはファイルシステムとレンダリング手段がない場合に推奨されないと説明。実行環境での動作は未検証。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入コマンドは `npx skills add https://github.com/op7418/guizang-social-card-skill --skill guizang-social-card-skill`。導入後、作りたいカードの種類、枚数、スタイル、素材などをエージェントに依頼する。READMEには例として「基于这篇文章做一套瑞士风小红书图文,5 张,IKB 蓝。」がある。レンダリング例は `node scripts/render.mjs <任务目录>`。この手順を実行しての確認はしていない。

## 変更履歴

- 2026-12-22: 初回登録
