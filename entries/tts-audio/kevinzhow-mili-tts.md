---
name: "mili-tts"
genre: "tts-audio"
url: "https://github.com/kevinzhow/mili-tts"
repo: "kevinzhow/mili-tts"
license: "Apache-2.0"
stars: 702
language: "Python"
created: "2026-12-28"
updated: "2026-12-31"
forks: 42
open_issues: 8
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 11
size_kb: 4988
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はv0.3.0を新版として紹介していますが、添付READMEには同日付のv0.3.1も掲載されています。v0.3.1ではluchuanアダプターなどの更新が説明されており、投稿のv0.3.0の内容とバージョンを区別する必要があります。 投稿にある合成時間と注文番号の読み上げテストは、投稿者による報告であり独立検証ではありません。READMEにはv0.3.1の記載もあるため、投稿が扱うv0.3.0の内容と区別してください。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/LIA_LiveInAwe/status/2138821714255786058"]
fetched_at: "2027-01-01T02:48:49.618830+00:00"
---

# mili-tts

## 出来ること

- 中国語テキストから24 kHz音声を合成するシステム。READMEはv0.3.0を中国語・英語のバイリンガル版と説明し、共通の音響モデルと音色アダプター3種を記載しています。ネイティブ環境とブラウザーでの利用方法も案内されています。

## 目的・背景

- 端末上やブラウザーで動かせる軽量な音声合成を目指す構成として説明されています。READMEのv0.3.0記載では、声を切り替える際に共通ベースを再利用する設計です。

## 依存関係

- READMEはRust製の中国語フロントエンドを「外部依存なし」と説明しています。全体の依存関係はREADMEに記載された範囲を参照してください。

## 実行条件

- READMEにはPython 3.11以降、ネイティブのx86_64およびARM64、ブラウザーのWebAssembly実行方法が記載されています。ブラウザー性能の記載はRelaxed SIMD対応環境など条件付きです。

対応言語: READMEはv0.3.0を中国語・英語のバイリンガル版と説明しています。中国語フロントエンドの詳細も記載されています。（出典: https://github.com/kevinzhow/mili-tts）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startおよびInstallを参照してください。重みはREADMEが案内するHugging Faceリポジトリで公開されています。

## 変更履歴

- 2027-01-01: 初回登録
