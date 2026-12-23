---
name: "Hydra"
genre: "other"
url: "https://github.com/hydra-synth/hydra"
flags: ["unverified"]
risk_notes: "READMEは実験的な開発中のソフトウェアと明記。投稿のAIエージェント連携・音楽連動は添付READMEでは確認できない。"
repo: "hydra-synth/hydra"
stars: 2802
forks: 327
open_issues: 104
size_kb: 131839
language: "JavaScript"
created: "2017-11-28"
updated: "2026-04-25"
archived: false
license: "AGPL-3.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/AKhomssi/status/2134022028139094060"]
fetched_at: "2026-12-23T11:46:42.792048+00:00"
---

# Hydra

## 出来ること

- オシレーターによる映像生成、回転・ピクセル化、テクスチャ合成、カメラ・動画・画像・画面入力、WebRTC経由の映像共有。p5.jsやThree.jsの描画結果も入力にできるとREADMEは説明している。

## 目的・背景

- アナログ・モジュラーシンセサイザーに着想を得た、ブラウザー上の映像ライブコーディング環境。複数の映像ストリームをリアルタイムに合成する。

## 依存関係

- 遠隔映像共有にはWebRTCとrtc-patch-bayを利用。p5.js、Three.js、Tone.jsは追加利用例として紹介されている。必須パッケージの完全な一覧は添付範囲では不明。

## 実行条件

- READMEではChromeまたはChromiumとWebGL対応マシンが必要。遠隔接続にはインターネット接続と通信を妨げないファイアウォール設定が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. https://hydra.ojack.xyz を開く。
2. ブラウザーのエディターで `osc(20, 0.1, 0.8).out()` を入力。
3. Ctrl+Enterで行を実行する。
4. `osc(20, 0.1, 0.8).rotate(0.8).out()` で回転を追加する。

## 変更履歴

- 2026-12-23: 初回登録
