---
name: "html-video"
genre: "video-gen"
url: "https://github.com/nexu-io/html-video"
repo: "nexu-io/html-video"
license: "Apache-2.0"
stars: 5067
language: "HTML"
created: "2026-05-27"
updated: "2026-12-23"
forks: 623
open_issues: 61
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 4
size_kb: 9600
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2123748194441933013"]
fetched_at: "2026-12-25T20:37:20.907647+00:00"
---

# html-video

## 出来ること

- プロンプト、記事URL、GitHubリポジトリを入力して、複数フレームのアニメーション動画を作成し、MP4として出力する。READMEでは21種類のテンプレート、フレームごとのテキスト編集、並べ替え、任意のAIサウンドトラックとナレーションを説明している。現行のレンダリングエンジンはHyperframes。

## 目的・背景

- READMEによると、HTML動画制作エンジンごとに異なる作成方式を学ぶ負担に対し、エージェントとテンプレートを介して入力から動画まで扱うメタレイヤーとして設計されている。

## 依存関係

- READMEに記載された現行レンダリング経路は、ヘッドレスChromiumでアニメーションHTMLをフレーム単位で記録し、ffmpeg（libx264）でMP4にエンコードする。オプションのサウンドトラックとナレーションにはMiniMaxを利用する。

## 実行条件

- READMEはローカルのブラウザスタジオとCLIを案内している。レンダリングはローカルで実行される。記事やリポジトリの取得、サウンドトラック生成など、一部の任意機能はネットワーク接続を必要とする。対応コーディングエージェントはREADMEに14種として列挙されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startに従い、リポジトリの3コマンド手順で起動する。起動後、ブラウザスタジオでプロンプトまたは記事・GitHubリポジトリのURLを入力し、テンプレートを選択して生成・編集し、MP4を書き出す。

## 変更履歴

- 2026-12-25: 初回登録
