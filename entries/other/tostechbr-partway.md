---
name: "partway"
genre: "other"
url: "https://github.com/tostechbr/partway"
repo: "tostechbr/partway"
license: "MIT"
stars: 32
language: "Swift"
created: "2026-09-23"
updated: "2026-09-24"
forks: 4
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 38
size_kb: 623
archived: false
flags: []
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2121958989474766997"]
fetched_at: "2026-12-19T06:12:40.920416+00:00"
---

# partway

## 出来ること

- macOSで音声からアプリ起動、新規ノート作成、ウェブサイトを開く、検索、テキスト入力を行う。READMEによると、発話途中の部分書き起こしをJevに送り、アプリ名が明確になった場合は発話途中に起動し、検索や入力などは発話の間を待つ。複数の指示を続けて話すこともできる。これらはREADME記載の説明であり、独立した実機検証結果ではない。

## 目的・背景

- 発話を最後まで待たずに音声操作を実行し、判断が必要な部分をJevの型付き判断と確率で処理するmacOSアプリ。READMEでは、Jevは文章を生成せず、発話から切り出された語句を選び、選択した語句をそのまま入力すると説明している。

## 依存関係

- Appleの音声認識機能とJev APIを使用する。APIキーが必要。音声認識は対応言語ではMac上で処理されるとREADMEに記載されている。実装はSwiftで、オフラインの判定ロジックとApple APIを使うアプリ部分から構成される。

## 実行条件

- Apple Silicon搭載Mac、macOS 14以降。READMEではmacOS 26でテストしたと記載。初回起動時にmacOSの「Open Anyway」操作が必要で、マイクと音声認識の許可、文字入力や⌘Nにはアクセシビリティ許可が必要。Jev APIキーを設定する。日本語の対応状況はREADMEから確認できない。

対応言語: READMEはMacの言語で音声認識すると説明。ポルトガル語は音声でテスト済み、英語はprobeでテストしたと記載。日本語を含む他言語の対応は確認できない。（出典: https://github.com/tostechbr/partway）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入方法：1) ReleasesからDMGをダウンロードして開き、partwayをApplicationsへ移動する。2) 未公証のため初回起動をmacOSに止められた場合、システム設定 → プライバシーとセキュリティ →「Open Anyway」を選ぶ。3) アプリのバーで⌥Spaceまたは▶を押し、Jev APIキーを入力してマイクと音声認識を許可する。4) 文字入力と⌘Nを使う場合はアクセシビリティ設定でpartwayを有効にする。ソースからのビルド方法もREADMEにあり、APIキー設定後に`make app`を実行する。

## 変更履歴

- 2026-12-19: 初回登録
