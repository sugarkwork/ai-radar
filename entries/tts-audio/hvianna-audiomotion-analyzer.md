---
name: "audioMotion-analyzer"
genre: "tts-audio"
url: "https://github.com/hvianna/audioMotion-analyzer"
flags: ["unverified"]
risk_notes: "描画品質や性能の比較は独立検証されていない。"
repo: "hvianna/audioMotion-analyzer"
stars: 987
forks: 103
open_issues: 25
size_kb: 70846
language: "JavaScript"
created: "2019-06-09"
updated: "2026-07-19"
archived: false
license: "AGPL-3.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/e1genqq/status/2122081757101223992"]
fetched_at: "2026-12-21T13:43:08.697852+00:00"
---

# audioMotion-analyzer

## 出来ること

- 音声スペクトラムをリアルタイムに描画する。対数・線形・知覚周波数尺度、最大240帯域、左右チャンネル、放射状表示、色のグラデーションを設定できる。

## 目的・背景

- 作者は音声プレーヤー audioMotion の一部として開発した分析器を、JavaScript プロジェクトで再利用できる独立モジュールにしたと説明している。

## 依存関係

- README によれば依存パッケージ不要の ES6+ モジュール。Web Audio と Canvas の JavaScript API を使用する。

## 実行条件

- ブラウザーでの ESM、グローバル変数による読み込み、Node.js プロジェクトへの導入方法が記載されている。キャンバスの無制限な拡大を防ぐには、コンテナーの CSS または width・height オプションで寸法を制限する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm i audiomotion-analyzer` を実行する。
2. `import AudioMotionAnalyzer from 'audiomotion-analyzer';` で読み込む。
3. `container` と `audio` の ID を持つ要素を用意し、`new AudioMotionAnalyzer(document.getElementById('container'), { source: document.getElementById('audio') });` で生成する。

## 変更履歴

- 2026-12-22: 初回登録
