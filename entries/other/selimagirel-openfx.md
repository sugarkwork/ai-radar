---
name: "OpenFX"
genre: "other"
url: "https://github.com/selimagirel/OpenFX"
repo: "selimagirel/OpenFX"
license: "MIT"
stars: 54
language: "JavaScript"
created: "2026-12-20"
updated: "2026-12-20"
forks: 9
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 16201
archived: false
flags: ["unverified"]
risk_notes: "Число пресетов и коллекций, а также заявленные возможности взяты из README; независимая проверка не выполнялась."
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/nagi_aiwatch/status/2135639997663637942"]
fetched_at: "2026-12-23T15:15:13.980886+00:00"
---

# OpenFX

## 出来ること

- READMEでは、ブラウザー上でピクセルアートのエフェクトやゲーム画面を編集できると説明されています。現在のフレームをPNGで保存するほか、クリップをスプライトシートとJSON、個別PNGとJSONで書き出せます。PanelsとScreensではレイヤー付きPNGも書き出せます。README記載の収録内容は108プリセット、7コレクションです。

## 目的・背景

- ゲーム用の攻撃エフェクトやメニューなどを作成し、ゲーム側に取り込むためのブラウザーエディターです。READMEによると、キャラクターのプレビューは配置確認用で、攻撃エフェクトの書き出しにはキャラクター本体は含まれません。画面例は見た目と操作状態を示すもので、ゲームロジックは利用者側で接続します。

## 依存関係

- READMEにはパッケージインストール、ビルド工程、APIキーは不要とあります。

## 実行条件

- READMEでは、Python 3でプロジェクトのindex.htmlがあるフォルダーから `python3 -m http.server 5230 --bind 127.0.0.1` を実行し、ブラウザーで `http://127.0.0.1:5230` を開く手順を案内しています。Windowsでは `py -m http.server 5230 --bind 127.0.0.1` を使います。Canvas 2DとES modulesに対応した最近のデスクトップブラウザーを推奨。HTMLをディスクから直接開くとJavaScript modulesがブロックされる場合があるとREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ソースをダウンロードして展開し、index.htmlのあるフォルダーで上記のPythonローカルサーバーを起動してブラウザーから開きます。エディターでプリセットを選んで調整し、必要な形式でエクスポートします。設定は現在のアドレスに紐づくブラウザーのローカルストレージに保存され、エクスポートは利用者のコンピューターにダウンロードされるとREADMEにあります。

## 変更履歴

- 2026-12-23: 初回登録
