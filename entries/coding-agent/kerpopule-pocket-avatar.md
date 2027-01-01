---
name: "Pocket Avatar"
genre: "coding-agent"
url: "https://github.com/kerpopule/pocket-avatar"
repo: "kerpopule/pocket-avatar"
license: "Apache-2.0"
stars: 85
language: "TypeScript"
created: "2026-12-30"
updated: "2027-01-01"
forks: 17
open_issues: 0
commits_30d: 20
commit_cadence: "daily"
commits_90d: 20
size_kb: 21261
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・性能・プライバシー上の説明は作者の記述であり、独立した実機検証は未確認。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/aiaicreate/status/2138824176576483761"]
fetched_at: "2027-01-01T08:05:06.256531+00:00"
---

# Pocket Avatar

## 出来ること

- 写真または用意されたキャラクターから、ブラウザーで音声付きアバターを作成するライブラリ／Webアプリ。READMEには、音声合成・音声再生に合わせた口の動き、会話、動画出力、カメラ画像の利用、複数の背景や表示範囲、オンデバイスの会話機能が記載されている。作者は31言語で話し、理解し、応答すると説明している。

## 目的・背景

- 顔・音声・聞き取りをブラウザー内で扱い、会話の「考える部分」はオンデバイスモデル、OpenAI形式のサービス、自前サーバー、独自関数から選ぶ設計。

## 依存関係

- READMEの開発手順はNode.js/npmを前提とする（`npm install`）。オンデバイス会話ではモデルを別途読み込む。全アセットを自サイトから配信するビルド手順では、READMEに約1.1 GBのモデル取得（`BRAIN=small`利用時はさらに約0.3 GB）とある。

## 実行条件

- READMEはブラウザーでの利用を説明している。オンデバイス会話について、作者は比較的新しいブラウザーと約2 GBの空きメモリーが必要と記載し、負荷が大きい場合は別のbrainへ戻ると説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: READMEは日本語を31言語の例として明示し、話す・理解する・応答する対象としている。（出典: https://github.com/kerpopule/pocket-avatar）

## 最短手順

- リポジトリをcloneし、`npm install`の後に`npm run dev`でサンプルを起動。アプリ全体は`npm run app`。ページへの埋め込みはREADME例の`<script type="module" src="https://cdn.jsdelivr.net/gh/kerpopule/pocket-avatar@1/dist/pocket-avatar.js"></script>`と`<pocket-avatar character="violet"></pocket-avatar>`を使う。READMEには`createAvatar`、`speak`、`converse`、`film`などのAPI例もある。

## 変更履歴

- 2027-01-01: 初回登録
