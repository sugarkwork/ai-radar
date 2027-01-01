---
name: "ClaudeとBlenderで短編を作るメイキング動画：灰色の3Dでカメラを決めてSeedance 2.5に渡す手順"
genre: "article"
url: "https://vfx-desk.com/articles/yt-jrops5xafoq"
published: "2026-12-22"
flags: ["unverified"]
risk_notes: "手順とDirector's Cutの説明は記事および作者のREADMEに基づく。記事内の制作時間・生成結果・品質上の効果は作者の報告で、独立実測ではない。記事はDirector's CutのREADMEとMITライセンスを確認したと記載するが、配布素材であるプロンプトとスキルの利用条件は未確認。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/VFXDESK/status/2138782075880976726"]
fetched_at: "2027-01-01T07:40:30.710989+00:00"
---

# ClaudeとBlenderで短編を作るメイキング動画：灰色の3Dでカメラを決めてSeedance 2.5に渡す手順

## テーマ

- Blenderなどで灰色の3Dブロックアウトを作ってカメラを決め、人物・場所の参照画像や音声と役割を分けて動画生成AIへ渡す短編制作の手順を紹介する。記事では、Luv SankhlaによるISRO題材の短編メイキング動画と、自作プリビズソフトDirector's Cutを扱う。

## 著者の主張

- 記事によると、作者は人物や小物を灰色の形で配置してカメラの動きを書き出し、人物シート・場所のシート・音声を用意して静止画を作り、選んだ静止画などをSeedance 2.5に渡す手順を説明している。投稿者は、人物シートの背景を灰色にすると人物の見た目がそろいやすく、動画にはカメラ情報、画像には人物の顔や光などを割り当てると述べる。これは作者の説明・経験談で、独立した効果検証ではない。

Director's Cutについて記事は、Three.js製のカメラ設計ツールとして、ショットサイズ・アングル・動きを選び、参照動画・最初のフレーム・プロンプト・camera.jsonを書き出すと説明する。作者のREADMEにも、灰色のシーンからカメラ参照動画とプロンプトを出力し、camera.jsonをBlenderなどへ渡す手順がある。README記載の起動条件はNode.js 20以降、Google Chrome、ffmpegで、テスト環境はmacOS。これは記事内の別配布物の説明であり、掲載対象は記事。

記事は、Blender（Cycles）でのレンダリング時間やAIクレジット消費なども紹介するが、数値は動画作者の報告として扱う。

## 裏取り・注意点

- 一次資料で記事本文と記事内リンク先のDirector's Cut公式GitHub READMEを確認。READMEは、Node.js 20以降・Chrome・ffmpeg、macOSでのテスト、カメラ参照動画・first-frame.png・prompt.txt・camera.jsonの出力を記載している。READMEのMIT表記も確認した。投稿文の大筋は記事と一致する。

記事の公開日は本文に2026.12.22と表示。記事は制作手順を紹介するナレッジ記事として登録し、作者の効果・制作時間・費用の報告を独立実測として扱わない。Director's Cutの実機動作確認はこの確認では行っていない。記事は、動画の英語自動字幕・概要欄・一部の動画フレームを参照したこと、配布プロンプトとスキルの中身・利用条件を確認していないことを明記している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事（公開日・手順・作者の報告）: https://vfx-desk.com/articles/yt-jrops5xafoq

Director's Cut公式GitHub README（機能・起動条件・出力形式・MIT表記）: https://github.com/workwithluvsankhla-commits/directors-cut-3d

## 変更履歴

- 2027-01-01: 初回登録
