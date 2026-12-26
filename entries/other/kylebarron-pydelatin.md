---
name: "pydelatin"
genre: "other"
url: "https://github.com/kylebarron/pydelatin"
repo: "kylebarron/pydelatin"
license: "MIT"
stars: 98
language: "C"
created: "2020-07-25"
updated: "2026-12-14"
forks: 12
open_issues: 4
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 21
size_kb: 2803
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2133004190196572599"]
fetched_at: "2026-12-26T06:44:05.158751+00:00"
---

# pydelatin

## 出来ること

- 標高または高さマップの配列から地形メッシュを生成します。2次元配列のほか、幅と高さを指定した1次元配列を入力でき、最大三角形誤差や三角形数・頂点数の上限などを設定できます。頂点と三角形インデックスを取得でき、`decode_ele`でMapbox Terrain RGBまたはTerrarium PNG配列を標高に変換できます。meshioを使った形式保存例もREADMEにあります。

## 目的・背景

- READMEでは、C++ライブラリ`hmm`のPythonラッパーとして、地形メッシュを生成するライブラリと説明されています。Delatin方式は任意のラスター格子に対応し、指定誤差に対して三角形数を抑える品質重視の方式として紹介されています。比較・性能の記述はREADME掲載者による説明とベンチマーク報告で、独立検証ではありません。

## 依存関係

- READMEの例ではNumPy配列を入力に使います。meshioによる保存例があり、Quantized Mesh保存例では`quantized-mesh-encoder`を使用します。Windowsでpipからソースビルドする場合はglmが前提条件と記載されています。

## 実行条件

- PythonパッケージとしてpipまたはCondaでインストールできます。WindowsではCondaでのインストールを強く推奨し、Windowsでpipを使ってソースからビルドする場合はglmが必要とREADMEに記載されています。OS別の詳細な対応版やPythonバージョンはREADMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install pydelatin`または`conda install -c conda-forge pydelatin`で導入し、`from pydelatin import Delatin`を読み込みます。高さ配列を`Delatin(terrain, max_error=30)`に渡し、`tin.vertices`と`tin.triangles`から頂点と三角形を取得します。配列は2次元なら(height, width)形状、1次元なら`height`と`width`の指定が必要です。

## 変更履歴

- 2026-12-26: 初回登録
