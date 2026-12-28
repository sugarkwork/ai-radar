---
name: "LCQRemesh"
genre: "3d-motion"
url: "https://github.com/3dlg-hcvc/lcqremesh"
repo: "3dlg-hcvc/lcqremesh"
license: "Apache-2.0"
stars: 37
language: "Python"
created: "2026-11-28"
updated: "2026-12-16"
forks: 7
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 44907
archived: false
flags: ["unverified"]
risk_notes: "READMEの説明に基づく登録で、実機での動作や処理時間は独立検証していない。CrossLiftを使う場合はNVIDIA GPUとCUDA 12 toolkitが必要。Mixamo由来メッシュはライセンス上配布されず、利用者自身で取得する必要がある。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/cutetoxicguy/status/2130995972499017775"]
fetched_at: "2026-12-28T01:56:09.956758+00:00"
---

# LCQRemesh

## 出来ること

- 三角形メッシュ（.objまたは.ply）を、目・口・四肢などの特徴に沿った閉じたエッジループを持つ四角形メッシュにリメッシュする。開いた境界を含む入力にも対応するとREADMEにある。出力には四角形メッシュ（quads.obj）、ループ等のレポート（report.json）、処理済み方向場（field.npz）、設定（config.yaml）が含まれる。README記載の機能であり、品質やアニメーション適性は独立検証していない。

## 目的・背景

- アニメーションで変形する特徴部に沿ったエッジループを持つ四角形メッシュを作ることを目的とする。READMEによれば、方向場から閉じたループを抽出して族にまとめ、ループを線形制約として混合整数の大域パラメータ化に組み込み、四角形を抽出する。

## 依存関係

- READMEのインストーラ説明では、サブモジュール、conda環境、C++ドライバーをセットアップする。CrossLiftを利用する構成では独自環境もセットアップされる。READMEはAutoRemesher、libQEx、OpenMesh等を利用していると記載。

## 実行条件

- README記載の導入条件はLinux、condaまたはmamba、git。CrossLift利用時はNVIDIA GPUとCUDA 12 toolkitが必要で、Gemini APIキーは任意。CrossLiftを使わない場合は--no-crossliftで導入し、AutoRemesherの方向場または用意済み方向場を渡せる。実行例：conda activate lcqremesh; lcqremesh mesh.obj -o out/ --quads 5000。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、公式リポジトリをcloneして./install.shを実行し、conda activate lcqremeshで環境を有効化する。次にlcqremesh mesh.obj -o out/ --quads 5000を実行する。CrossLiftを使わない場合は./install.sh --no-crossliftの後、--field autoremesherまたは--field field.npzを指定する。

## 変更履歴

- 2026-12-28: 初回登録
