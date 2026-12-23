---
name: "Still2Rig PSD"
genre: "image-gen"
url: "https://github.com/shinshin86/still2rig-psd"
flags: ["unverified"]
risk_notes: "v0.1 alpha。単一の中立表情画像から実用的な閉眼・口差分を安定して得られるとは限らない。Codex経由では画像と切り抜きを外部の画像生成へ送信する承認が必要。"
repo: "shinshin86/still2rig-psd"
stars: 215
forks: 20
open_issues: 0
size_kb: 3199
language: "JavaScript"
created: "2026-08-29"
updated: "2026-12-11"
archived: false
license: "MIT"
commits_30d: 34
commits_90d: 98
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/tetumemo/status/2122823350229835892"]
fetched_at: "2026-12-23T08:05:25.379153+00:00"
---

# Still2Rig PSD

## 出来ること

- See-throughまたはCodex画像生成を使い、キャラクター画像をレイヤー付きPSDに組み立てる。READMEによると、内蔵WebUIでまばたき、口、髪、全身の動きや位置・拡大を確認できる。正面のバストアップ画像が適しており、生成部分の境界にずれが残る場合がある。

## 目的・背景

- 一枚絵の隠れた部分を補い、PSDの構造を検査して動きをプレビューするためのツール。READMEは表情素材が不足する場合に報告すると説明している。

## 依存関係

- 共通ツールはNode.js 20.19以上、Python 3.9以上。See-through経路では承認済みColab L4またはGPU上のSee-throughを利用する。Colab経路にはGo 1.25以上と別途インストールするColab MCP Goが必要。Codex経路には画像生成へのアクセスが必要。

## 実行条件

- PNG、JPEG、WebPをエージェントに渡す。Codex経路はローカルGPU不要。Colab経路では接続承認が必要で、トークン付きURLは共有しない。ローカルSee-throughの実行コマンドは同梱されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- プロジェクトルートで `npm install` と `python3 -m pip install -r requirements-local.txt` を実行する。画像を添付し、Codexで `Use $still2rig-psd to make a layered PSD avatar from this image. Check the result and tell me how to open the preview.` と依頼する。方式を選び、必要な送信を承認する。生成後に `npm run preview` を実行し、表示されたローカルURLで確認する。

## 変更履歴

- 2026-12-23: 初回登録
