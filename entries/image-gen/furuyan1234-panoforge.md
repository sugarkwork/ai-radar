---
name: "360° AI Panorama Generator"
genre: "image-gen"
url: "https://github.com/FURUYAN1234/panoforge"
repo: "FURUYAN1234/panoforge"
license: "MIT"
stars: 0
language: "JavaScript"
created: "2026-05-13"
updated: "2026-12-25"
forks: 0
open_issues: 0
commits_30d: 20
commit_cadence: "daily"
commits_90d: 50
size_kb: 2507
archived: false
flags: ["unverified"]
risk_notes: "投稿抜粋のFURU Voice Lensや漫画制作エコシステムの機能は、このREADMEでは確認できません。READMEが説明する対象は360度パノラマ生成ツールです。生成品質や記載された処理の実用性は独立検証されていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/FURUYAN123456/status/2132882219018727574"]
fetched_at: "2026-12-26T09:29:02.760274+00:00"
---

# 360° AI Panorama Generator

## 出来ること

- テキストまたは1枚の画像から360度の正距円筒図法パノラマ画像を生成・拡張し、内蔵3Dビューワーで確認・キャプチャできます。READMEはGeminiとOpenAIの両方に対応すると説明しています。

## 目的・背景

- 漫画・動画制作などで使う360度背景素材の生成を想定した実験的ツールとして紹介されています。

## 依存関係

- Windowsローカル版の初回起動では、ランチャーがNode.js、アプリの依存関係、MCP接続用ビルドを準備するとREADMEにあります。AI API機能にはインターネット接続と利用するプロバイダーのAPIキーが必要です。

## 実行条件

- README記載のローカル版手順は、ZIP全体を展開し、Windowsで `start_panorama_generator.bat` を実行する方法です。AI API機能の利用にはプロバイダーのAPI料金が別途かかる場合があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Geminiで直接生成する場合は、Geminiに接続して「テキストから生成」を選び、シーンと画風を入力して「文章から360°を直接生成」を実行します。生成後は「ビューワー」で水平線、背面、天井、床を確認し、必要に応じて全景JPEGをダウンロードします。構図を先に確認する場合は「元画像を生成して構図を確認」からプレビューし、「360°パノラマに拡張」を実行します。

## 変更履歴

- 2026-12-26: 初回登録
