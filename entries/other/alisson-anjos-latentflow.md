---
name: "LatentFlow"
genre: "other"
url: "https://github.com/alisson-anjos/LatentFlow"
repo: "alisson-anjos/LatentFlow"
license: "MIT"
stars: 15
language: "Python"
created: "2026-12-03"
updated: "2026-12-20"
forks: 2
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 29395
archived: false
flags: ["unverified"]
risk_notes: "READMEではearly previewとされ、マルチGPU検証表は6モデルファミリーの2×A40構成を対象としています。3～8 GPU構成とRTX 5090でのマルチGPU動作は未検証と記載されています。その他の機能・性能の説明もREADMEの記述として扱い、独立確認済みとはしていません。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/Machinedelusion/status/2134777480019943769"]
fetched_at: "2026-12-21T03:41:08.136838+00:00"
---

# LatentFlow

## 出来ること

- READMEによると、ノードベースの画面でAI学習パイプラインを組み立て、データセットを準備するPyTorch中心のスタジオです。LoRA/DoRA学習、ワークフローテンプレート、複数の拡散モデル系統、単一プロセスのPyTorchマルチGPU学習などを説明しています。記載された機能や検証結果はREADME上の説明です。

## 目的・背景

- AIモデル学習パイプラインの構築とデータセット準備を視覚的に行うことを目的とする、README記載のearly previewプロジェクトです。

## 依存関係

- READMEはPure PyTorchを掲げ、アプリ構成をFastAPI、ReactFlow、SQLiteと説明しています。個別機能の全依存関係はこのREADME抜粋からは確認できません。

## 実行条件

- README記載のアプリは単一ポート(:8000)構成です。マルチGPU設定例はTrainer Engineで方式とGPU数を選び、block parallelではGenerative BackboneのTraining Offloadingをnoneにする手順です。2×A40の検証記述があり、3～8 GPU構成とRTX 5090のマルチGPUは未検証とされています。

対応言語: READMEはUI言語としてEN、PT、ES、ZH、RUの5言語を挙げています。これはUIの言語であり、生成・学習機能が扱う自然言語の対応範囲を示す記述ではありません。（出典: https://github.com/alisson-anjos/LatentFlow）
日本語対応: README記載のUI言語一覧に日本語は含まれていません。機能が扱う自然言語の日本語対応は、このREADMEから確認できません。（出典: https://github.com/alisson-anjos/LatentFlow）

## 最短手順

- マルチGPU学習のREADME記載手順: Trainer Engineノードを開き、Multi-GPU Strategyにpytorch_block_parallelまたはpytorch_data_parallelを設定し、GPU Countを2にします。block parallelを使う場合はGenerative BackboneのTraining Offloadingをnoneにします。これはREADMEに掲載された手順で、ここでは実行確認していません。

## 変更履歴

- 2026-12-21: 初回登録
