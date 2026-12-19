---
name: "wavesurfer.js"
genre: "other"
url: "https://github.com/katspaugh/wavesurfer.js"
repo: "katspaugh/wavesurfer.js"
license: "BSD-3-Clause"
stars: 10506
language: "TypeScript"
created: "2012-03-04"
updated: "2026-12-18"
forks: 1768
open_issues: 9
commits_30d: 29
commit_cadence: "daily"
commits_90d: 87
size_kb: 51648
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/AKhomssi/status/2133979103867064342"]
fetched_at: "2026-12-19T02:23:15.235956+00:00"
---

# wavesurfer.js

## 出来ること

- 公式READMEでは、Webアプリ向けのインタラクティブな音声波形描画・音声再生ライブラリと説明されている。公式プラグインとして、音声区間の表示、タイムライン、ミニマップ、音量制御、マイク録音、スペクトログラムなどが紹介されている。

## 目的・背景

- Webアプリに波形表示と音声再生を組み込むためのライブラリ。READMEによると、音声は指定URLから取得してブラウザー内でデコードする。大きな音声ファイルはメモリ制約でデコードに失敗する場合があり、READMEは事前デコードしたピークデータの利用を推奨している。

## 依存関係

- npmパッケージ `wavesurfer.js` を利用する。READMEにはTypeScript型定義がパッケージに含まれ、別途 `@types/wavesurfer.js` のインストールは不要とある。

## 実行条件

- READMEはWebアプリ、ブラウザー内のWeb Audioによる音声デコードを説明している。外部ドメインの音声を取得する場合は、そのドメインが適切なCORSヘッダーを許可する必要がある。大きなファイルではブラウザーのメモリ制約が影響する場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順：`npm install --save wavesurfer.js` で導入し、`import WaveSurfer from 'wavesurfer.js'` で読み込む。次に `WaveSurfer.create({ container: '#waveform', waveColor: '#4F4A85', progressColor: '#383351', url: '/audio.mp3' })` のようにインスタンスを作成する。READMEにはUMDスクリプトタグを使う方法も掲載されている。

## 変更履歴

- 2026-12-19: 初回登録
