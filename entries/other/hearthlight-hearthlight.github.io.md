---
name: "Hearthlight"
genre: "other"
url: "https://github.com/Hearthlight/hearthlight.github.io"
repo: "Hearthlight/hearthlight.github.io"
license: "MIT"
language: "JavaScript"
archived: false
flags: ["unverified"]
risk_notes: "READMEでは、全10章・8人のヒーロー・Party Modeはテストボットでプレイされ、実プレイヤーによる通しテストは未実施とされています。"
stars: 36
forks: 13
open_issues: 16
size_kb: 23568
created: "2026-09-28"
updated: "2026-12-21"
commits_30d: 0
commits_90d: 100
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/dextune/status/2122706072469455300"]
fetched_at: "2026-12-23T02:41:33.091241+00:00"
---

# Hearthlight

## 出来ること

- READMEによると、Hearthlightはブラウザーで遊べるストーリー主導のピクセルアートゲームです。ダンジョンやボスを含む冒険をソロまたは最大8人で遊べます。Party Modeではスマートフォンをコントローラーとして接続でき、ゲームパッドやキーボードにも対応します。ブラウザー版はインストール不要で、デスクトップ版はMac、Windows、Linux向けに配布されています。

## 目的・背景

- READMEでは、Hearthlightを趣味のデモと説明しています。ゲーム内のスプライト、テクスチャ、モデル、音はコードで生成すると記載されています。

## 依存関係

- ブラウザー版はJavaScript ES modulesを直接実行し、ビルド手順やnpmのインストールは不要とREADMEに記載されています。Three.js 0.170とブラウザー用ライブラリーは`vendor/`に含まれます。デスクトップ版の起動・ビルドにはNode.js 24とnpmが必要です。

## 実行条件

- ブラウザーでソースから実行する場合はPython 3が必要です。ゲームはJavaScript modulesを使用するため、`index.html`を直接開かず、リポジトリ内で`python3 tools/devserver.py 8765`を実行してローカルサーバー経由で開きます。Windowsでは`py -3 tools/devserver.py 8765`を使います。デスクトップ版はNode.js 24とnpmを使い、`desktop`ディレクトリで`npm ci`、続けて`npm start`を実行します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Gitをインストールし、`git clone https://github.com/Hearthlight/hearthlight.github.io.git`を実行してリポジトリを取得します。ZIPをダウンロードして展開する方法もREADMEにあります。
2. ブラウザーで遊ぶ場合はPython 3を用意し、リポジトリのフォルダーで`python3 tools/devserver.py 8765`を実行します。Windowsでは`py -3 tools/devserver.py 8765`を使います。README記載のローカルURLを開き、終了時はCtrl+Cを押します。
3. デスクトップアプリを起動する場合はNode.js 24とnpmを用意し、`desktop`で`npm ci`、`npm start`を実行します。

## 変更履歴

- 2026-12-23: 初回登録
