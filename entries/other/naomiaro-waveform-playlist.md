---
name: "Waveform Playlist"
genre: "other"
url: "https://github.com/naomiaro/waveform-playlist"
repo: "naomiaro/waveform-playlist"
license: "MIT"
stars: 1715
language: "TypeScript"
created: "2013-02-12"
updated: "2027-01-01"
forks: 338
open_issues: 93
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 105787
archived: false
flags: ["unverified"]
risk_notes: "添付READMEはdevブランチのnext版について説明している。安定版の仕様とは区別が必要。実機での動作は未確認。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/awe0_io/status/2138949970967613666"]
fetched_at: "2027-01-01T23:19:50.570289+00:00"
---

# Waveform Playlist

## 出来ること

- READMEでは、複数トラック上のクリップ編集、キャンバスによる波形表示、20種類以上のTone.jsエフェクト、AudioWorklet録音、WAV書き出し、時間同期注釈、テーマ設定、MIDI再生とピアノロール表示を機能として挙げている。

## 目的・背景

- React、Tone.js、Web Audio APIを使ったマルチトラック音声エディター兼プレイヤー。

## 依存関係

- READMEのnext版インストール例は `@dawcore/react`、`@waveform-playlist/playout`、`@waveform-playlist/core`、`tone`、`@dnd-kit/react`。READMEはReact 19が必要とし、複数のpeer dependencyについても説明している。

## 実行条件

- READMEが説明するnext版ではReact 19が必要。Tone.jsエンジンを使わない場合のMediaElement playoutや独自adapterの構成も記載されている。OS要件は添付READMEに記載なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- next版の導入例: `npm install @dawcore/react@next @waveform-playlist/playout@next @waveform-playlist/core@next tone @dnd-kit/react`。Quick Startでは `@dawcore/react` から再生・停止UI、`@dawcore/react/web-audio` からproviderとwaveform、`@dawcore/react/tone-adapter` からadapter、`@waveform-playlist/core` からaudioTrackを読み込み、音声トラックを含むarrangementをproviderへ渡している。

## 変更履歴

- 2027-01-02: 初回登録
