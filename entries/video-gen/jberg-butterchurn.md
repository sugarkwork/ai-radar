---
name: "Butterchurn"
genre: "video-gen"
url: "https://github.com/jberg/butterchurn"
repo: "jberg/butterchurn"
license: "MIT"
stars: 2033
language: "JavaScript"
created: "2018-04-22"
updated: "2026-04-20"
forks: 177
open_issues: 27
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 33565
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/awe0_io/status/2138949970967613666"]
fetched_at: "2027-01-01T23:17:39.371438+00:00"
---

# Butterchurn

## 出来ること

- MilkdropビジュアライザーのWebGL実装です。READMEの使用例では音声ノードを接続し、プリセットを読み込んで描画します。

## 目的・背景

- 音声に合わせたビジュアルをWebアプリケーションに組み込む用途が示されています。READMEにはWebamp、ブラウザー拡張、音楽ストリーミングサーバーなどの連携例があります。

## 依存関係

- READMEの導入手順では`butterchurn`と`butterchurn-presets`をpnpm、yarn、またはnpmで追加します。

## 実行条件

- READMEはWebGL 2に対応するブラウザーが必要としています。対応可否を確認する`isSupported`の例も掲載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、AudioContextとcanvasを用意し、`butterchurn.createVisualizer(audioContext, canvas, {width, height})`で初期化します。音声ソースまたはマイクのaudio nodeを`connectAudio`で接続し、`butterchurn-presets`からプリセットを取得して`loadPreset`に渡し、`render()`を呼び出します。

## 変更履歴

- 2027-01-02: 初回登録
