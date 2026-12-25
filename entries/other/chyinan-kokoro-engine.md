---
name: "Kokoro Engine"
genre: "other"
url: "https://github.com/chyinan/Kokoro-Engine"
flags: ["unverified"]
risk_notes: "コアコードはMITだが、内蔵VRM・Live2DモデルとSDKには別の利用条件がある。対応OS、具体的な依存バージョン、SQLite・llama.cpp・各API互換性の詳細は添付READMEでは確認できない。"
repo: "chyinan/Kokoro-Engine"
stars: 207
forks: 18
open_issues: 0
size_kb: 147537
language: "Rust"
created: "2026-02-16"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2123642495795974409"]
fetched_at: "2026-12-25T08:51:48.352416+00:00"
---

# Kokoro Engine

## 出来ること

- Live2DのKokoro、VRMのTsumugi、自作キャラクターカードを選択できる。キャラクターごとに独立した会話と記憶を持ち、文字・音声での会話や画像共有に対応するとREADMEは説明している。設定の探索画面からキャラクター、テーマ、MODを取得できる。

## 目的・背景

- 外見と音声を備え、長期記憶を持つAIキャラクターをデスクトップで利用するためのプロジェクト。

## 依存関係

- Live2D表示にLive2D Cubism SDKを使用する。内蔵VRMモデルTsumugiはVRoidのAvatarSample_Aを基にしている。SDKと各モデルの利用条件は個別に確認する必要がある。

## 実行条件

- 初回の「快速体验」はAPIキーなしで試せるとREADMEに記載されている。自由な対話には設定からローカルモデルまたはクラウドサービスを接続する。対応OSや必要スペックは添付READMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEのリリースリンクからインストーラーを取得する。
2. 初回起動時に「快速体验」を選ぶ。
3. 自由な対話を使う場合は「设置 → 模型与 API」でローカルモデルまたはクラウドサービスを接続する。

## 変更履歴

- 2026-12-25: 初回登録
