---
name: "BvhMesh"
genre: "other"
url: "https://github.com/sig-pku/BvhMesh"
repo: "sig-pku/BvhMesh"
license: "MIT"
stars: 26
forks: 0
open_issues: 0
size_kb: 5007
language: "Python"
created: "2026-12-18"
updated: "2026-12-22"
archived: false
commits_30d: 6
commits_90d: 6
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/ssh4net/status/2135589351509856318"]
fetched_at: "2026-12-24T07:15:55.667510+00:00"
---

# BvhMesh

## 出来ること

- 公式READMEによると、画像または点群を入力して、アーティストスタイルの3Dメッシュを生成します。画像入力と点群入力のPython推論例があり、最終メッシュと、ステッチ前のtriangle soupをOBJ形式で出力する例が示されています。READMEは、10,000面を超える場合も含め約15秒で生成できること、非多様体エッジがゼロで winding が整合することをプロジェクトの特徴として説明しています。これらの性能・品質値はREADME上の説明です。

## 目的・背景

- READMEでは、頂点を並列生成してから面を復元する方式では、接続予測の誤りが無効な表面へ伝播しうる課題に対し、三角形を並列に予測してメッシュへ接続する face-first の方式を提案しています。

## 依存関係

- READMEのセットアップ例はconda環境とsetup.shを使い、Python 3.10、PyTorch 2.8.0、CUDA 12.8でテストしたと記載しています。CUDA 12.4と13.0も対応対象として記載されています。推論例ではチェックポイントが必要で、Hugging Faceからcheckpoints/へ取得する手順が示されています。

## 実行条件

- README記載のテスト環境はLinux、Python 3.10、PyTorch 2.8.0、CUDA 12.8です。CUDA 12.4および13.0も対応すると記載されています。画像または点群の推論例はdevice="cuda"とCUDA autocastを使用しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順は、リポジトリをcloneしてディレクトリへ移動し、bash setup.shを実行、conda activate bvhmeshで環境を有効化します。続いてREADME記載のコマンドでHugging Faceの事前学習済みチェックポイントをcheckpoints/へ取得し、READMEの画像または点群のPython例を実行します。

## 変更履歴

- 2026-12-24: 初回登録
