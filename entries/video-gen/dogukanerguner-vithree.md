---
name: "vithree"
genre: "video-gen"
url: "https://github.com/dogukanerguner/vithree"
flags: ["unverified"]
risk_notes: "READMEはプロジェクトを「new, one maintainer」と説明している。記載された機能や制作例はREADME上の説明であり、独立した動作確認ではない。"
repo: "dogukanerguner/vithree"
stars: 13
forks: 0
open_issues: 1
size_kb: 371728
language: "JavaScript"
created: "2026-12-23"
updated: "2026-12-26"
archived: false
license: "MIT"
commits_30d: 88
commits_90d: 88
commit_cadence: "daily"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Machinedelusion/status/2136586030664810525"]
fetched_at: "2026-12-26T11:39:48.174448+00:00"
---

# vithree

## 出来ること

- READMEによると、three.js/WebGLのシーンから音声付きMP4をレンダリングできる。JSON形式の脚本を使う制作方法では、キャラクター、セット、カメラワーク、リップシンク付き音声、字幕、効果音、音楽を扱う。スタジオでタイムラインを確認・編集でき、スチル確認やlint、変更フレームだけのレンダリング手順も案内されている。

## 目的・背景

- 動画をコードで作る考え方をリアルタイム3Dに適用し、three.jsのシーンを動画化するプロジェクト。READMEは、脚本をプレーンなデータとして手書き・生成でき、コーディングエージェントがスチルを確認して構図を修正する制作ループも説明している。

## 依存関係

- READMEに記載された実行要件はNode.js 20以上、PATH上のffmpeg、ChromeまたはChromium。Chromeの場所が通常と異なる場合はCHROME_PATHを設定する案内があり、WindowsではChromeがない場合にEdgeを使うとされている。

## 実行条件

- READMEの最短例は、リポジトリをcloneしてnpm installを実行し、npm run devでスタジオを起動、npm run render little-botでレンダリングする手順。READMEはLinux、macOS、WindowsをCIでテストしていると記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ```bash
git clone https://github.com/dogukanerguner/vithree
cd vithree
npm install
npm run dev
npm run render little-bot
```
READMEではレンダリング結果の例を1920×1080、60 fps、音声付きMP4として示している。

## 変更履歴

- 2026-12-26: 初回登録
