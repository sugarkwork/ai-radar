---
name: "ChrisHKAI-Video：Xリンクから作者本人が主役の3Dフィギュア紹介動画を作る手順"
genre: "article"
url: "https://x.com/i/article/2118243955150348288"
published: "2026-11-05"
flags: ["unverified"]
risk_notes: "記事本文は今回X上で直接取得できず、作者記事を掲載した二次ページで内容を確認。記事には作者自身がテスト段階と記載し、Appleシリコン搭載Macでのみテスト済み、Windows/Linuxおよび他モデルは未テストとしている。約1.5時間のレンダリング等も作者の説明であり、独立実測ではない。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ChrisHKAI/status/2124425331415392274"]
fetched_at: "2026-12-26T23:02:37.754331+00:00"
---

# ChrisHKAI-Video：Xリンクから作者本人が主役の3Dフィギュア紹介動画を作る手順

## テーマ

- 作者ChrisによるChrisHKAI-Videoの紹介と利用手順。Claude Code向けSkillにXのクリエイターリンク等を渡し、作者本人を模した3Dフィギュアが登場する短い自己紹介動画を作る流れを説明する。記事によれば、画像はBlenderでフレームごとにレンダリングし、音はPythonで生成する。

## 著者の主張

- 作者の説明では、インストール後にXリンクを渡し、16:9または9:16を選択。候補となるストーリー、冒頭と結末、フィギュア画像を確認し、ローカルのストーリーページや絵コンテページで修正・承認してから本レンダリングへ進む。絵コンテではプレビュー、ラフ編集、音の候補を確認でき、変更箇所だけ再レンダリングするとしている。記事記載の環境要件はBlender 5.2以降、Node 22以降、Python 3.9以降、ffmpeg、ヘッドレスChrome、GPU。出力は既定で約30秒、1920×1080または1080×1920・30 fps。

## 裏取り・注意点

- 記事は具体的な手順を載せた作者のナレッジ資料として採用。本文はXで直接取得できず、作者名と元記事リンクを示す掲載ページで確認した。公式GitHub READMEも照合し、リポジトリの説明はClaude Code向けの動画Skillで、Xリンクから3Dビニールフィギュアの短編を作るものとして記事の概要と整合した。記事の環境条件・所要時間・出力仕様・性能に関する記述は作者の説明であり、独立した動作検証はしていない。記事はAppleシリコン搭載Macでのみテスト済み、Windows/Linuxおよび他のエージェント・モデルは未テスト、Skillはテスト段階と述べている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 作者記事の掲載ページ（原記事へのリンクと手順本文）: https://inspirationworld.ai/en/prompts/drama-workshop/tutorials/chrishkai-vinyl-figure-shorts
公式リポジトリREADME: https://github.com/ChrisHKAI/ChrisHKAI-Video

## 変更履歴

- 2026-12-26: 初回登録
