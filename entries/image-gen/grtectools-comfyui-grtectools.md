---
name: "GRTecTools"
genre: "image-gen"
url: "https://github.com/GRTecTools/ComfyUI-GRTecTools"
repo: "GRTecTools/ComfyUI-GRTecTools"
license: "AGPL-3.0"
flags: ["unverified"]
risk_notes: "モザイク設定の結果はREADME記載の固定24画像テストにおける作者報告で、独立実測ではない。3D設定では不足1件・漏れ1件、2D設定では約5/24件の漏れが報告されている。ComfyUIやPythonの対応バージョン、およびREADME末尾が入力内で途切れているため、LM Studioの実行条件の全容は確認できない。"
stars: 0
forks: 1
open_issues: 0
size_kb: 218
language: "Python"
created: "2026-12-29"
updated: "2026-12-31"
archived: false
commits_30d: 13
commits_90d: 13
commit_cadence: "weekly"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/aiaicreate/status/2138083340976877914"]
fetched_at: "2026-12-31T08:48:20.536836+00:00"
---

# GRTecTools

## 出来ること

- READMEによると、YOLO検出モデルを指定して画像内の対象を検出し、ピクセル化、ぼかし、塗りつぶし、線などの方式でマスク処理するComfyUIノードを含む。顔や手など、モデルが検出できる対象にも利用可能と説明されている。ほかに、ローカルLM Studioを使った短い指示からのKrea 2向け画像プロンプト生成、逐次プロンプト、テキスト結合・入力・表示・ノートのノードがある。

## 目的・背景

- READMEでは、モザイク処理は性器向け設定から始まったが、検出モデルとtarget_classesを合わせれば他の検出対象にも使えると説明している。高解像度画像で小さな対象を拾うため、まず画像全体を検出し、検出がなければ元解像度のタイルを検出する方式を記載している。

## 依存関係

- モザイク処理には利用者が用意するYOLO検出モデルが必要で、READMEはComfyUI/models/ultralytics/への配置を案内している。LM Studio LLM PromptにはLM Studioのローカルサーバーが必要。v0.3.1の変更履歴ではopenai SDKを依存関係として宣言したと記載されている。

## 実行条件

- ComfyUI Managerから導入するか、リポジトリをComfyUI/custom_nodesへcloneする手順がある。READMEは検出デバイスとしてcpu、cuda、autoを挙げ、生成と併用する場合はcpu、バッチ処理ではcudaを使えると案内している。ComfyUI・Pythonの対応バージョンはREADME内で確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUI Managerで導入するか、ComfyUI/custom_nodesへリポジトリをcloneする。モザイクノードを使う場合はYOLOモデルをComfyUI/models/ultralytics/へ置き、model_name_1とtarget_classesを設定する。必要に応じてmodel_name_2、confidence、モザイク方式、mask、タイル検出、deviceを調整する。LM Studio LLM PromptではLM Studioのローカルサーバーを起動し、ノードのuser_inputとmodelを設定する。

## 変更履歴

- 2026-12-31: 初回登録
