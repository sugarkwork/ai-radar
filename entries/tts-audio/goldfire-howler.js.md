---
name: "howler.js"
genre: "tts-audio"
url: "https://github.com/goldfire/howler.js"
repo: "goldfire/howler.js"
stars: 25496
forks: 2291
open_issues: 422
size_kb: 32239
language: "JavaScript"
created: "2013-01-28"
updated: "2025-11-23"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/RealMarvelX/status/2134639455474442400"]
fetched_at: "2026-12-20T21:59:29.029603+00:00"
---

# howler.js

## 出来ること

- READMEによると、Web Audio APIを優先し、HTML5 AudioへフォールバックするJavaScript音声ライブラリ。音声の再生、ループ、音量変更、フェード、音声スプライト、空間音響、ステレオパンを扱える。

## 目的・背景

- Webアプリやゲームの音声再生を共通APIで管理するためのライブラリ。READMEはブラウザ間の音声処理の差を吸収する設計を説明している。

## 依存関係

- READMEでは外部依存関係なしと説明されている。空間音響用のhowler.spatialはhowler.coreを必要とする。

## 実行条件

- JavaScriptとWeb Audio APIまたはHTML5 Audioを利用できるブラウザ。モバイルSafariの再生にはユーザー入力後という条件がREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い `npm install howler` を実行する。`import {Howl} from 'howler';` で読み込み、`const sound = new Howl({src: ['sound.webm', 'sound.mp3']});` で音源を指定し、`sound.play();` で再生する。音源ファイルを配置する必要がある。

## 変更履歴

- 2026-12-20: 初回登録
