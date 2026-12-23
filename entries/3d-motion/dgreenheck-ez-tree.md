---
name: "EZ-Tree"
genre: "3d-motion"
url: "https://github.com/dgreenheck/ez-tree"
repo: "dgreenheck/ez-tree"
license: "MIT"
stars: 1862
language: "JavaScript"
created: "2024-04-22"
updated: "2026-07-16"
forks: 249
open_issues: 9
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 100108
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/Y0urDumble/status/2135411920500908152"]
fetched_at: "2026-12-23T06:27:23.699590+00:00"
---

# EZ-Tree

## 出来ること

- READMEでは、調整可能な多数のパラメーターを持つ手続き型樹木生成器として説明されています。生成コードはライブラリとしてアプリに取り込め、ブラウザー用アプリでは樹木を作成してPNGまたはGLBで書き出せるとされています。Three.jsのシーンへ生成した樹木を追加する例と、複数樹木向けにカメラ距離で詳細度を切り替えるLOD機能も記載されています。

## 目的・背景

- READMEは、樹木生成コードをライブラリとして利用する方法と、単体のブラウザーアプリを案内しています。

## 依存関係

- 利用例はThree.jsのシーンへの追加を示しています。README内でnpmパッケージの導入コマンドは示されていますが、依存パッケージの一覧やバージョン条件はこの資料から確認できません。

## 実行条件

- ライブラリ導入例は `npm i @dgreenheck/ez-tree` です。ローカルで単体アプリを実行する手順として、ライブラリを先にビルドする必要があるとの説明に続き `npm install`、`npm run app` が示されています。Dockerでは `docker compose build`、`docker compose up -d` の手順があります。Node.jsやDockerの必要バージョンはREADMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い `npm i @dgreenheck/ez-tree` で導入し、`new Tree()` でインスタンスを作成します。`tree.options.seed` や `tree.options.trunk.length`、`tree.options.branch.levels` などを設定して `tree.generate()` を呼び、生成したtreeをThree.jsの `scene` に追加します。パラメーター変更後は再度 `generate()` を呼ぶ必要があるとREADMEに記載されています。

## 変更履歴

- 2026-12-23: 初回登録
