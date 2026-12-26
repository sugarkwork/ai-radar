---
name: "OpenComplex2"
genre: "other"
url: "https://github.com/ocx-lab/OpenComplex2"
repo: "ocx-lab/OpenComplex2"
license: "Apache-2.0"
stars: 45
language: "Python"
created: "2024-11-28"
updated: "2026-12-17"
forks: 6
open_issues: 0
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 8
size_kb: 1864
archived: false
flags: ["unverified"]
risk_notes: "推論にはHugging Face上のv2.5チェックポイントが必要で、READMEでは利用条件への同意が案内されています。承認は自動と記載されていますが、利用条件の内容はここでは確認していません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/wquguru/status/2133002733066326390"]
fetched_at: "2026-12-26T07:27:38.404410+00:00"
---

# OpenComplex2

## 出来ること

- READMEの説明では、OpenComplex2 v2.5はポリマー配列とリガンドSMILESを入力として、生体分子の全原子3D構造と構造アンサンブルをmmCIF形式で生成するモデルです。対象としてタンパク質、RNA、DNA、小分子リガンドおよびそれらの複合体を挙げています。

## 目的・背景

- 単一の静的構造に限らず、複数サンプルから構造状態の違いを扱うことを目的とする、とREADMEは説明しています。アンサンブル比較やgFEPスコア計算は下流タスクの利用例として説明されており、READMEにある説明を独立した性能評価とは区別してください。

## 依存関係

- README記載の基本要件はPython 3.10以上、PyTorch 2.6以上（2.10推奨）です。小分子リガンドにはRDKitが必要です。推論にはOpenComplex2 v2.5のチェックポイント `oc2_params.pt` が必要で、READMEではHugging Faceの配布ページで利用条件に同意して取得する手順を案内しています。

## 実行条件

- CUDAが既定で、GPU推論には環境に合ったCUDA版PyTorchをインストールするようREADMEにあります。CPU実行はCLIの `--device cpu --no-compile`、またはPython APIの `device="cpu", compile=False` で指定できます。READMEはCPU推論が小さな入力でもかなり遅いと説明しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、v2.5.0を取得して仮想環境を作成し、対応するPyTorchを導入した後、リポジトリのルートで `python -m pip install .` を実行します。利用条件に同意して `oc2_params.pt` を取得し、`OC2_CHECKPOINT` にそのパスを設定します。例の推論は `oc2 --ckpt oc2_params.pt --protein ACDEFGHIK:examples/protein.a3m` で実行し、`outputs/sample_0000.cif` を出力します。

## 変更履歴

- 2026-12-26: 初回登録
