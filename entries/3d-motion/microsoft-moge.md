---
name: "MoGe"
genre: "3d-motion"
url: "https://github.com/microsoft/MoGe"
repo: "microsoft/MoGe"
license: "unknown"
stars: 3262
language: "JavaScript"
created: "2024-09-23"
updated: "2026-12-14"
forks: 260
open_issues: 100
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 12895
archived: false
flags: ["unverified"]
risk_notes: "投稿にある「A100で約60ms/画像」はREADMEではA100またはRTX3090、FP16、ViT-Lの条件付きで記載されています。READMEの現行記載ではMoGe-3も案内されており、速度値がどの版に適用されるかは明記されていません。コードのライセンスと重みの利用条件は、添付READMEだけでは確認できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/hsianghui/status/2134956539538817149"]
fetched_at: "2026-12-21T16:39:08.399850+00:00"
---

# MoGe

## 出来ること

- 公式READMEによると、単眼のオープンドメイン画像から点群マップ、深度マップ、法線マップ、カメラFOVを推定します。MoGe-2のモデル一覧にはmetric scaleと法線に対応する複数モデル、MoGe-3にはmetric scaleと法線に対応するモデルが掲載されています。READMEはA100またはRTX3090、FP16、ViT-Lで画像あたり60msとしていますが、適用するモデル版は明記されていません。

## 目的・背景

- 単一画像からメートルスケールの3Dジオメトリを推定するモデルです。公式READMEには、真のFOVを任意入力すると精度をさらに高められると記載されています。

## 依存関係

- READMEは依存関係をpyproject.tomlで宣言するとしています。uvではtorchとtorchvisionがCUDA 13.0のwheel indexに固定され、別のCUDA版を使う方法も記載されています。追加の依存関係はREADMEだけでは特定できません。

## 実行条件

- Python 3.10以降が必要です。READMEではmacOSは非対応とされ、MoGe-3がTriton上に構築されたFlexGEMMに依存し、TritonにmacOS wheelがないことを理由に挙げています。GPUを使う推論例はCUDA deviceを指定しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのuv手順は、`git clone https://github.com/microsoft/MoGe.git`、`cd MoGe`、`uv sync`です。推論例では `moge.model.v3` から `MoGeModel` を読み込み、`MoGeModel.from_pretrained("microsoft/moge-3-vitl").to(device)` で重みをロードし、RGB画像を0〜1に正規化したテンソルにして `model.infer(input_image)` を実行します。出力には点群、深度、カメラ内部パラメータ、マスクが含まれ、法線は任意です。これはREADME掲載手順であり、ここでは実行確認していません。

## 変更履歴

- 2026-12-22: 初回登録
