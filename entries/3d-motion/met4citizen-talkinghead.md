---
name: "TalkingHead (3D)"
genre: "3d-motion"
url: "https://github.com/met4citizen/TalkingHead"
repo: "met4citizen/TalkingHead"
license: "MIT"
stars: 1769
language: "JavaScript"
created: "2023-08-14"
updated: "2026-12-20"
forks: 388
open_issues: 10
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 13
size_kb: 94211
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能・対応言語は作者による説明です。独立した実機検証は行っていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/AKhomssi/status/2136930551508480178"]
fetched_at: "2026-12-27T03:42:48.773760+00:00"
---

# TalkingHead (3D)

## 出来ること

- ブラウザーで3Dアバターを表示し、音声合成とリアルタイムのリップシンクを行うJavaScriptクラスです。GLB形式の全身アバターとMixamoアニメーション（FBX）に対応するとREADMEにあります。アバターにはMixamo互換リグとARKit・Oculusのviseme用blend shapeが必要です。Three.js/WebGLを使うと説明されています。

## 目的・背景

- 音声で話し、口の動きや表情を同期させる3DアバターをWebアプリに組み込むためのクラスです。READMEには、絵文字を表情に変換する機能も記載されています。

## 依存関係

- READMEのCDN例はThree.js 0.186とTalkingHead 1.8のモジュールをimport mapで読み込みます。READMEはThree.js/WebGLを描画に使うと説明しています。

## 実行条件

- ブラウザー上で利用するJavaScriptクラスです。READMEではGLBアバターとMixamoアニメーション（FBX）を扱う場合のリグおよびblend shape要件を示しています。既定のGoogle Cloud TTSを使う場合はTTSサービスとの連携設定が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、TalkingHeadモジュールとThree.jsをimport mapで読み込み、DOM要素を取得して`new TalkingHead(element, options)`を呼び出します。例では`ttsEndpoint`、`jwtGet`、`lipsyncModules`、`mixerGainSpeech`を指定しています。趣味用途向けの最小例は`examples/minimal.html`として案内され、Google TTS APIキーを加える手順が記載されています。

## 変更履歴

- 2026-12-27: 初回登録
