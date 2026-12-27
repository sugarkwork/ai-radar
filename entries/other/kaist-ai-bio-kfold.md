---
name: "K-Fold"
genre: "other"
url: "https://github.com/kaist-ai-bio/kfold"
repo: "kaist-ai-bio/kfold"
license: "Apache-2.0"
stars: 39
language: "Python"
created: "2025-10-28"
updated: "2026-12-23"
forks: 4
open_issues: 1
commits_30d: 18
commit_cadence: "weekly"
commits_90d: 33
size_kb: 8673
archived: false
flags: ["unverified"]
risk_notes: "READMEの性能説明は作者側の主張です。実用時の再現性や独立した性能検証は確認していません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/peter_xie3/status/2124871261297729849"]
fetched_at: "2026-12-27T14:13:56.079299+00:00"
---

# K-Fold

## 出来ること

- 公式READMEによると、K-Foldは非結合状態の生体分子から、結合に伴う構造変化と複合体構造を予測します。抗体–抗原、分子グルー型分解剤、GPCR、キナーゼなどを対象に挙げ、タンパク質–リガンド結合親和性を予測するaffinity headも記載されています。これらの性能説明はREADMEに記された作者側の主張です。

## 目的・背景

- READMEは、apo（非結合）からholo（結合）へのdiffusion bridgeで、分子の集合と形状変化をモデル化すると説明しています。

## 依存関係

- READMEによると、タンパク質配列表現に事前学習済みAtlasLM、構造表現にTriProRepを使用します。これらとK-Foldのパラメータは初回使用時にHugging Faceから自動取得されます。apo構造の準備には既定でAtlasFoldを使います。

## 実行条件

- Python 3.11以降が必要です。READMEにはPyPIからの`pip install kfold`、またはソースからのeditable install手順が記載されています。推論はYAML/JSONのクエリファイルまたはそのディレクトリを入力して実行できます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例：`pip install kfold`の後、`kfold --input examples/8and.yaml --out-dir predictions/`を実行します。カーネルは`--kernel {auto,triton,cuequiv,torch}`で選べ、既定の`auto`は利用可能性に応じてTriton、cuEquivariance、PyTorchを選択します。

## 変更履歴

- 2026-12-27: 初回登録
