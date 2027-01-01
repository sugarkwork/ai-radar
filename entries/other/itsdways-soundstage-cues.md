---
name: "Soundstage Cues"
genre: "other"
url: "https://github.com/itsdways/soundstage-cues"
repo: "itsdways/soundstage-cues"
license: "MIT"
stars: 0
language: "JavaScript"
created: "2026-12-30"
updated: "2026-12-30"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 359
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/BeyondTheBoxCN/status/2138432449374035990"]
fetched_at: "2027-01-01T21:54:23.508581+00:00"
---

# Soundstage Cues

## 出来ること

- 風・水の環境音や足音、しぶき、きしみ、UIクリックなどを、最大8レイヤーのシーンとして配置・編集できます。各レイヤーの開始・終了、繰り返し間隔、音量、位置、遮蔽量、ミュートを設定し、移動するリスナーの経路に沿ってプレビューできます。シーンJSON、ミックスWAV、個別レイヤーのステレオWAVを出力できます。WAVはPCM16、16/22.05/44.1/48 kHzに対応。READMEでは、素材は録音音ではなくプロシージャルなスケッチで、試作やサウンドデザインの検討用と説明されています。

## 目的・背景

- 位置と時間に沿ったレイヤー構成、移動するリスナー、再利用可能なシーンファイルを使い、ゲームや映像向けの空間音響案を作成するローカルツールです。READMEは、出力が簡略化されたステレオモデルであり、OpenAI記事のバイノーラル音響レンダラーではないと説明しています。

## 依存関係

- ブラウザーでプレビューする場合はWeb Audio実装が必要です。Node.js CLIはNode 20以上を推奨。静的HTTPサーバーで配信でき、npm installは不要とREADMEに記載されています。

## 実行条件

- リポジトリを取得し、リポジトリ内で `python3 -m http.server 8080 --bind 127.0.0.1` を実行してブラウザーで開きます。`file://` ではモジュールスクリプトが動かない場合があります。音声デバイスがなくてもレンダリングとWAV出力は可能です。CLIでは `node src/cli.mjs examples/shoreline.json shoreline.wav` の形式で出力できます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、リポジトリを取得し、静的HTTPサーバーで配信して開き、`Quiet shoreline` を再生することです。リスナーの移動またはキュー位置を変更して比較し、シーンJSONまたはWAVを出力します。ヘッドホンを使う場合は安全な音量で比較するようREADMEに記載されています。

## 変更履歴

- 2027-01-01: 初回登録
