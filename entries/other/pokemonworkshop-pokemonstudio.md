---
name: "Pokémon Studio"
genre: "other"
url: "https://github.com/PokemonWorkshop/PokemonStudio"
repo: "PokemonWorkshop/PokemonStudio"
license: "unknown"
stars: 259
language: "TypeScript"
created: "2022-07-01"
updated: "2026-12-22"
forks: 38
open_issues: 147
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 25
size_kb: 73451
archived: false
flags: ["unverified"]
risk_notes: "READMEはゲームテキストの編集・翻訳機能を説明していますが、利用者向けの対応言語一覧や日本語対応は確認できません。LICENSE.mdの内容は添付READMEに含まれていないため、ライセンス条件は不明です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2123778400695599228"]
fetched_at: "2026-12-26T01:03:24.749609+00:00"
---

# Pokémon Studio

## 出来ること

- ゲームのクリーチャーやアイテムなどのデータ、設定、テキストを編集できます。テキストの翻訳、Pokémon SDK（ゲームエンジンとスターターキット）の更新にも対応するとREADMEに記載されています。Tiledで管理するマップとマップリンクを専用コンバーターでPSDK形式に変換できます。イベント管理はversion 3.0で追加予定とされています。

## 目的・背景

- モンスター育成ゲームを作るためのスタンドアロン編集ソフトとして説明されています。

## 依存関係

- 開発セットアップにはNode.js 22.17.0が必要です。リポジトリをcloneした後、サブモジュールを初期化し、`npm i`で依存関係をインストールする手順がREADMEにあります。アプリからPSDKプロジェクトを起動して操作するには、PSDKバイナリが必要です。

## 実行条件

- 開発起動は`npm start`、ローカルプラットフォーム向けのパッケージ作成は`npm run package`とREADMEに記載されています。PSDKバイナリアーカイブはWindows、Linux、macOS M1以降向けとされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 22.17.0を用意し、リポジトリをclone、サブモジュールを初期化して`npm i`を実行します。PSDKバイナリアーカイブを取得して内容を`psdk-binaries`フォルダーへ展開し、`npm start`で開発環境を起動します。

## 変更履歴

- 2026-12-26: 初回登録
