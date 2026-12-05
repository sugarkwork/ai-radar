---
name: "Anatomy Reveal"
genre: "coding-agent"
url: "https://github.com/annnguyentt/anatomy-reveal-skill"
repo: "annnguyentt/anatomy-reveal-skill"
stars: 126
forks: 12
open_issues: 0
size_kb: 2620
language: "JavaScript"
created: "2026-10-15"
updated: "2026-10-15"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/3three_AI/status/2125791906022175110"]
fetched_at: "2026-11-26T04:14:31.173492+00:00"
---

# Anatomy Reveal

> 出典の確認日時: 2026-11-26 04:14 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- 物体の写真または名前を入力として、細かな部品で構成したアイソメトリック解剖図を作成し、回転・分解操作ができるページと、物体の特徴や分解・再組立を見せるMP4動画を生成するスキルです。READMEによると、動画は30 fpsで、縦・正方形・横など複数の画面比率に対応します。

## 目的・背景

- 物体の構造や機能を、操作できる図と短い紹介動画で見せるためのエージェントスキルです。READMEには、82部品のエスプレッソマシンを使った作例が掲載されています。

## 依存関係

- README記載の要件はNode.js 20以降、Google Chrome・Chromium・Microsoft Edgeのいずれか、ffmpeg、ImageMagick 7です。ブラウザが自動検出されない場合はCHROME_PATHを設定します。

## 実行条件

- SKILL.md形式のスキルを読み込めてシェルコマンドを実行できるエージェントで利用できます。スキル非対応のエージェントにはSKILL.mdを直接渡せるとREADMEは説明しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- スキルをエージェントのスキルディレクトリへ配置し、エージェントに対象物の名前または写真を渡して生成を依頼します。手動の場合は、node scripts/new-project.mjs my-objectでプロジェクトを作成し、README記載のobject/build.mjs、motion/build.mjs、npm run render、npm run encodeなどを実行します。

## 変更履歴

- 2026-12-05: 初回登録
