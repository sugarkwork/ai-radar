---
name: "Hydra"
genre: "other"
url: "https://github.com/ojack/hydra"
repo: "ojack/hydra"
stars: 283
forks: 15
open_issues: 2
size_kb: 92602
language: "unknown"
created: "2022-06-13"
updated: "2022-10-27"
archived: false
license: "AGPL-3.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Y0urDumble/status/2131487075488919840"]
fetched_at: "2026-12-27T16:15:26.218796+00:00"
---

# Hydra

## 出来ること

- ブラウザー上で映像をライブコーディングし、ソースの合成、色や座標の変換、Webカメラ・画像・動画・画面キャプチャの取り込み、別ウィンドウのHydraからの映像ストリーム利用ができる。READMEでは実験中・開発中と説明されている。

## 目的・背景

- アナログのモジュラーシンセサイザーに着想を得て、Web上のストリーミングによる映像ソースと出力のリアルタイム接続を探るツールとして説明されている。

## 依存関係

- READMEによると、オンライン版はWebGL対応のChromeまたはChromiumで動作する。ローカル実行にはNode.js、Yarn、npmが必要と記載されている。

## 実行条件

- オンライン版は https://hydra.ojack.xyz を開いて使用する。READMEではWebGL対応マシン上のChromeまたはChromiumのみ対応と記載されている。ローカル実行にはNode.js、Yarn、npmが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- オンライン版を開き、エディターまたはブラウザーコンソールで `osc(20, 0.1, 0.8).out()` を実行するとオシレーター映像を出力できる。READMEには `s0.initCam()` と `src(s0).out()` によるWebカメラ表示、`.rotate()` や `.pixelate()` による変換例も掲載されている。

## 変更履歴

- 2026-12-27: 初回登録
