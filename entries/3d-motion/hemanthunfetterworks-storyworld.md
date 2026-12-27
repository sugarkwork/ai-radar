---
name: "Storyworld"
genre: "3d-motion"
url: "https://github.com/HemanthUnfetterworks/storyworld"
repo: "HemanthUnfetterworks/storyworld"
license: "MIT"
stars: 3
language: "JavaScript"
created: "2026-12-25"
updated: "2026-12-25"
forks: 0
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 1461
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/CY160909/status/2137081641130508408"]
fetched_at: "2026-12-27T09:32:24.947483+00:00"
---

# Storyworld

## 出来ること

- READMEによると、AIコーディングツール向けのスキルで、プロジェクトを読み取り、3Dスクロールサイトや動画、または両方を作る。ストーリーを`story.js`、見た目やカメラを`theme.js`で編集でき、テーマやカメラの設定例もある。動画はフレーム単位でレンダリングする手順が掲載されている。これらはREADMEの説明であり、実機での動作は未確認。

## 目的・背景

- 機能の羅列ではなく、人物・困難・変化を軸にしたストーリーでプロジェクトを紹介することを意図している。READMEは、各場面を前の場面と「but」または「so」でつなぎ、スクリプトで物語の構成をチェックすると説明している。

## 依存関係

- READMEにはNode.js 20.19以降が必要とある。画像チェックと動画にはChromeおよび`npm i --prefix ~/.cache/storyworld puppeteer-core`、動画にはさらに`ffmpeg`が必要と記載されている。

## 実行条件

- READMEの手順では、Claude Codeのプラグインとして導入するか、スキルフォルダを対応ツールのスキル配置先へコピーする。起動例は「make it 3D」。生成前に質問へ回答する流れが説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. README記載の方法でスキルを導入する。2. Node.js 20.19以降を用意する。画像チェックや動画を使う場合はREADME記載のChrome、`puppeteer-core`、`ffmpeg`の条件を確認する。3. AIコーディングツールに「make it 3D」と依頼し、質問に回答する。生成後は`story.js`で物語、`theme.js`で見た目やカメラを編集する。

## 変更履歴

- 2026-12-27: 初回登録
