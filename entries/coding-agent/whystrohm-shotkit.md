---
name: "Shotkit"
genre: "coding-agent"
url: "https://github.com/whystrohm/shotkit"
repo: "whystrohm/shotkit"
license: "Apache-2.0"
stars: 109
language: "Python"
created: "2026-05-08"
updated: "2026-12-22"
forks: 22
open_issues: 2
commits_30d: 47
commit_cadence: "daily"
commits_90d: 100
size_kb: 226566
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能説明および作者が掲載する実行例に基づく登録。投稿の「一言で動画全体を組み立てる」等の効果は独立検証されていない。CanvasはMac向けでPython 3.10以降が必要。READMEに記載がないその他のOS・実行条件は不明。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/CY160909/status/2124356592279691325"]
fetched_at: "2026-12-26T18:58:38.571679+00:00"
---

# Shotkit

## 出来ること

- 動画の企画から絵コンテ、フレーム確認、ラフカット作成までを支援する。ショットごとに構図・角度・カメラの動き・画面上の文言を計画し、絵コンテを生成する。写真や動画を素材として割り当て、不足ショットを生成する機能もREADMEに記載されている。Claude Codeプラグインのほか、Mac向けCanvasがある。README記載の機能であり、性能は独立検証されていない。

## 目的・背景

- ブランドの一貫性を保ちながら動画のショットを計画・確認し、必要な素材を選んで編集へ渡すためのツール。READMEは、作者による実行例として25ショットを計画し22ショットを先にスケッチ、生成フレームを確認して不一致分を作り直した事例を紹介している。

## 依存関係

- READMEはCanvasについてPython 3.10以降が必要と記載。Claude Codeプラグインの実行に必要な依存関係の全容は、確認できたREADME本文からは不明。

## 実行条件

- Claude Codeでは `/plugin install shotkit --marketplace whystrohm/shotkit` で導入し、例として `/shotkit:shotkit 30-second launch video for https://example.com, 9:16` を実行する。CanvasはMac向けで、Releasesから取得後 `./start.sh --open` で起動する手順がREADMEにある。CanvasはPython 3.10以降が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeで `/plugin install shotkit --marketplace whystrohm/shotkit` を実行し、続けて `/shotkit:shotkit 30-second launch video for https://example.com, 9:16` のように動画の内容・長さ・画角を指定する。READMEの長尺向け手順では、企画とショット数を承認した後、`sk generate output/ --model flux-3-edit --prompts flux --sketches` でスケッチを生成する例が示されている。

## 変更履歴

- 2026-12-26: 初回登録
