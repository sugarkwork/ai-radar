---
name: "PlayGen2"
genre: "3d-motion"
url: "https://github.com/MajorDavidZhang/PlayGen-2"
repo: "MajorDavidZhang/PlayGen-2"
stars: 4
forks: 2
open_issues: 2
size_kb: 224
language: "Python"
created: "2026-11-05"
updated: "2026-11-05"
archived: false
license: "Apache-2.0"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/Machinedelusion/status/2119597589532450910"]
fetched_at: "2026-11-22T16:00:50.072961+00:00"
---

# PlayGen2

> 出典の確認日時: 2026-11-22 16:00 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- 学習済みモデルでワールド状態を推論し、別のRGBレンダラーでビューを生成するローカルデモです。Globalモードは静的マップ全体を読み込んで固定し、Localモードは書き出された近傍領域のみで初期化します。セッションAPIではresetでスポーン地点・モード・シードを選び、advance(action)で生成ビューと明示的なエンティティ・プレイヤー状態を返します。

## 目的・背景

- ViZDoom、WADファイル、学習データセット、クラウドアカウントなしで、事前学習済み重みとシーンデータを使った推論デモをローカル実行する構成です。元のゲームエンジンは実行中に使いません。シーンはFreedoom2 MAP01を基にし、占有マップ上で6つの出入口を恒久的に開いています。ランプは追加されていません。

## 依存関係

- Python 3.10以上と、実行デバイスに適したPyTorchビルドが必要です。任意のfast追加機能はNumbaレイキャスティングを有効にし、省略時はNumPyを使います。事前学習済み重みはGitHub Releasesから取得してweights/に置き、シーンファイルはassets/freedoom2_map01/に配置します。重みはsafetensors形式で、シーンアーカイブは数値配列のみを含みpickleを使わずに読み込まれます。サードパーティコードとFreedoom由来アセットには各々のライセンスが適用されます。

## 実行条件

- README記載の手順でリポジトリを取得し、仮想環境を作成してpip install -e '.[fast]'を実行します。重みを取得・展開した後、python -m playgen2.server --device autoで起動します。既定ポート8090が使用中なら--portを指定できます。CUDAでは--device cuda --amp bf16を使用でき、MPSとCPUではFP32を使います。Apple GPU実行にはMPS Conv3D対応のPyTorchが必要です。既定のレンダラーは8回のdenoising stepを使い、--sampling-steps 4で呼び出し回数を減らせます。--layout-onlyではRGB重みなしで実行できます。サーバーは既定でloopbackにbindし、認証付きの公開ホスティングではありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEのInstall手順に従い、Python仮想環境を作成してpip install -e '.[fast]'を実行します。
2. GitHub Releasesのv0.1.0からplaygen2-weights.zipを取得し、リポジトリ直下に展開します。
3. python -m playgen2.server --device autoを実行します。
4. ブラウザー画面でスポーン地点と初期化モードを選び、Reset、Runの順に操作します。W/Sで移動、A/Dで旋回、Spaceで攻撃、Eで使用します。矢印キーとタッチボタンも利用できます。

## 変更履歴

- 2026-12-05: 初回登録
