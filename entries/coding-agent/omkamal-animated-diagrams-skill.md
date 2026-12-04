---
name: "animated-svg"
genre: "coding-agent"
url: "https://github.com/omkamal/animated-diagrams-skill"
repo: "omkamal/animated-diagrams-skill"
stars: 72
forks: 15
open_issues: 0
size_kb: 22511
language: "HTML"
created: "2026-06-12"
updated: "2026-06-12"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/Yarad_ai/status/2126411485404332200"]
fetched_at: "2026-11-28T22:31:43.474523+00:00"
---

# animated-svg

## 出来ること

- 自然言語の説明や既存のPNG・SVG・Mermaid・PlantUML図から、GSAP 3タイムラインを使ったアニメーション図を作成するClaude Codeスキル。READMEはMP4、GIF、静的SVG、操作可能なHTMLを出力形式として挙げ、アーキテクチャ図、シーケンス図、フローチャート、概念図、Pythonコード解説などに対応すると説明している。

## 目的・背景

- 技術図や概念図を、動きやナレーションに合わせた説明用アニメーションとして制作し、複数の形式で受け渡すことを目的とする。

## 依存関係

- README記載の主な依存・連携要素はNode.js 22以上、GSAP 3、ヘッドレスChrome、FFmpeg、HyperFrames。アイコン素材の検索・取得にはIconifyを使うと説明されている。

## 実行条件

- Claude Codeのスキルとして導入して利用する。READMEはNode.js 22以上を掲げている。描画はヘッドレスChromeからFFmpegを使う方式で、ネットワーク通信は制作時のみと説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- スキルを導入した後、Claude Codeに「このアーキテクチャ図をアニメーションにして」などと依頼する。READMEによると、ClaudeがSVGシーンを作成して動きを付け、描画・結果の視覚確認を行い、生成ファイルを渡す。

## 変更履歴

- 2026-12-04: 初回登録
