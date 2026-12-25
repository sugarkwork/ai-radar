---
name: "Frostfire Forge"
genre: "other"
url: "https://github.com/Frostfire-Interactive/Frostfire-Forge"
repo: "Frostfire-Interactive/Frostfire-Forge"
license: "unknown"
stars: 106
language: "TypeScript"
created: "2024-04-13"
updated: "2026-12-24"
forks: 10
open_issues: 0
commits_30d: 19
commit_cadence: "weekly"
commits_90d: 92
size_kb: 48671
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、全デプロイでBun、MySQL、別配布のGatewayとAssetsサーバーが必要。チャット翻訳はLanguage ServiceサブモジュールとGit LFS上のモデルファイルに依存し、Python環境がない場合は原文のまま送信される。LICENSEは取得情報でunknown。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2123695342432506007"]
fetched_at: "2026-12-25T13:47:46.567907+00:00"
---

# Frostfire Forge

## 出来ること

- 作者のREADMEでは、Frostfire Forgeをベータの2D MMOゲームエンジンプラットフォームと説明している。ゲームサーバーはGatewayに登録し、Assetsサーバーからマップ、スプライト、ゲーム資源を取得する。Assetsサーバーはタイルエディターによるリアルタイムのマップ更新にも対応すると記載されている。チャット行の翻訳はLanguage Serviceのオフラインモデルで各リスナーの言語向けに処理する構成。これらはREADMEに記載された機能説明で、独立した動作検証ではない。

## 目的・背景

- READMEでは、開発者や趣味で制作する人がマルチプレイヤーの世界を作るための2D MMOエンジンプラットフォームとして紹介されている。

## 依存関係

- README記載の必須要件はBun、MySQL、Frostfire Forge Gateway、Frostfire Forge Assets。Dockerは任意。翻訳を利用する場合はLanguage ServiceのGitサブモジュール、Git LFSで管理されるモデルファイル、および同サービスのREADMEに従って作成するPython環境も必要。

## 実行条件

- READMEによるとGatewayの`bun setup`をエンジンの`bun setup`より先に実行する。GatewayとAssetsサーバーをエンジン起動前に用意し、環境変数で接続先や認証情報を設定する。翻訳用Python環境がない場合もサーバーは動作し、チャット行は翻訳されず原文のまま送信される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの開発セットアップ記載から、まずGatewayをセットアップし、Assetsサーバーを起動する。次にエンジンをセットアップし、README記載の環境変数（データベース、Gateway、Assetsサーバー等）を設定する。翻訳を使う場合は`git lfs install`を行い、`git clone --recurse-submodules`または既存チェックアウトで`git submodule update --init`を実行する。その後`src/language-service`でPython仮想環境を作り、`python -m pip install -r translator/requirements.txt`を実行する。

## 変更履歴

- 2026-12-25: 初回登録
