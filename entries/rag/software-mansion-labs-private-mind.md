---
name: "Private Mind"
genre: "rag"
url: "https://github.com/software-mansion-labs/private-mind"
repo: "software-mansion-labs/private-mind"
stars: 442
forks: 57
open_issues: 38
size_kb: 248246
language: "TypeScript"
created: "2025-05-23"
updated: "2026-12-25"
archived: false
license: "unknown"
commits_30d: 75
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2132702699271377322"]
fetched_at: "2026-12-26T11:15:34.852760+00:00"
---

# Private Mind

## 出来ること

- 作者の説明では、端末上でのAIチャット、PDF・TXT・Markdown・HTML・CSV文書への質問と出典箇所の表示、任意で有効化するウェブ検索、画像入力、端末内音声入力、対応モデルの選択や独自モデルの追加に対応します。モデルをダウンロードした後は、チャット・文書機能・音声入力をオフラインで使えるとしています。これらはREADMEに記載された機能説明で、独立した動作確認を示すものではありません。

## 目的・背景

- READMEは、会話や文書、埋め込みを端末内に置き、アカウントや提供元サーバーを使わずに利用する設計を掲げています。ウェブ検索を有効にした場合は検索クエリが端末外へ送られる、と説明しています。

## 依存関係

- 開発環境としてNode 20以上、Yarn、および対象プラットフォームのネイティブ開発ツールが必要です。iOSはXcodeとiOS 17.0以上、AndroidはAndroid Studioと記載されています。

## 実行条件

- アプリはApp StoreとGoogle Playで配布されています。ソースからの起動は、リポジトリをcloneして`yarn`を実行した後、`yarn ios`または`yarn android`を実行する手順です。モデルはアプリに同梱されず初回利用時にHugging Faceからダウンロードするため、初回はネットワーク接続が必要です。大きなモデルには十分な空きメモリが必要とREADMEにあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの開発手順は、`git clone https://github.com/software-mansion-labs/private-mind.git`、`cd private-mind`、`yarn`の順に実行し、iOSなら`yarn ios`、Androidなら`yarn android`でビルド・起動します。ネイティブビルドが既にある場合は`yarn start`で開発サーバーのみ起動できます。

## 変更履歴

- 2026-12-26: 初回登録
