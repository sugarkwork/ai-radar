---
name: "MoonReel"
genre: "video-gen"
url: "https://github.com/siri2moon/moonreel"
repo: "siri2moon/moonreel"
license: "MIT"
language: "TypeScript"
created: "2026-10-25"
updated: "2026-12-13"
archived: false
flags: ["unverified"]
risk_notes: "詳細な導入手順はStudio READMEに案内されているが、本文が提供されていないため、この資料だけでは細かな実行条件や依存関係を確認できない。Meta Muse連携は非公式ブリッジmuse2apiを使い、セッションCookieを利用するとREADMEに記載されている。Museの規約との適合性は確認できない。"
stars: 96
forks: 19
open_issues: 0
size_kb: 18015
commits_30d: 12
commits_90d: 35
commit_cadence: "weekly"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/beautysheep1/status/2138787304504201233"]
fetched_at: "2027-01-01T10:16:07.127073+00:00"
---

# MoonReel

## 出来ること

- READMEによると、アイデアからAI脚本、登場人物の一貫性を保つキーフレーム、Meta Museによるシーン動画、字幕付きMP4のレンダリングまでを扱い、完成動画から縦型Shortsを3本作る。出力形式は縦型9:16とYouTube向け16:9。これらはREADMEに記載された機能説明で、独立した動作確認ではない。

## 目的・背景

- READMEは、Metaの公式開発者APIに動画生成モデルがなく、Muse動画生成がMuseアプリ内に限られるという背景を挙げ、muse2apiを介して生成をHTTP呼び出しとして扱う制作パイプラインを説明している。公式APIの状況に関する記述はREADME上の説明。

## 依存関係

- READMEの概要手順にはPostgreSQLとmuse2apiを起動するDocker Compose、pnpm、環境変数MUSE2API_KEYの設定が記載されている。パッケージ欄ではStudioにNext.js 16、PostgreSQL、pg-boss、FFmpeg、muse2apiを挙げる。詳細な版や構成はリンク先Studio READMEを確認できていない。

## 実行条件

- READMEの概要手順はmoonreel-studioディレクトリで依存関係をインストールし、Docker ComposeでPostgreSQLとmuse2apiを起動、DBのpushとseedを行い、開発サーバーとworkerを別々に起動する流れ。Muse連携には利用者自身のmuse.aiアカウントを使うと記載されている。詳細な導入条件は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の概要: `cd moonreel-studio`、`pnpm install`、`.env.example`を`.env`へコピーして`MUSE2API_KEY`を設定、`docker compose up -d`、`pnpm db:push && pnpm db:seed`を実行し、muse.aiアカウントを接続する。その後、別々の端末で`pnpm dev`と`pnpm worker`を起動する。キーやセッションCookieを公開・コミットしないようREADMEが注意している。

## 変更履歴

- 2027-01-01: 初回登録
