---
name: "Tree-Ising"
genre: "other"
url: "https://github.com/TheQuantumGOAT/Tree-Ising"
repo: "TheQuantumGOAT/Tree-Ising"
license: "unknown"
stars: 15
language: "Python"
created: "2026-11-10"
updated: "2026-11-11"
forks: 1
open_issues: 1
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 58
archived: false
flags: ["unverified"]
risk_notes: "ライセンスは取得情報でunknownです。READMEの参照結果は掲載された実験値であり、この確認では再実行・独立検証していません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/ai_hakase_/status/2120777119995215915"]
fetched_at: "2026-12-05T22:23:06.388043+00:00"
---

# Tree-Ising

## 出来ること

- READMEによると、BF16モデル重みの一部を符号反転や2の累乗単位で変更して推論ループを修復する実験用コードです。出力行ごとにforward-pass統計からQUBOを構成し、simulated annealing（SA）、simulated bifurcation（SB）、連続値ベースライン、評価、実験的な反復修復ループを含みます。README掲載のQwen3.5-0.8B参照表では、SA/SBのベンチマーク値と変更重み数が示されています。これらはソースアーカイブに含まれる参照値で、ここでの独立実測ではありません。

## 目的・背景

- READMEは、言語モデルの推論ループを重みの疎な編集で修復する手法と実験パイプラインを説明しています。コードリリースには古典的なSA/SB修復パイプラインが含まれ、量子proof-of-concept実験は論文で説明され、別のハードウェア手順とされています。

## 依存関係

- 基本インストールはPyYAMLのみ。モデル修復・生成にはREADME記載の再現用依存関係が必要で、Linux x86_64・Python 3.11向けに依存バージョンが固定されています。READMEはPyTorch 2.13.0、vLLM 0.32.0、Transformers 5.19.0などを記載し、この依存セットがCUDA 13パッケージを解決すると説明しています。元実験のソースアーカイブにはCUDA 12.9と記載され、実行時にはインストール済みランタイムに対応するNVIDIAドライバーを選ぶよう案内しています。

## 実行条件

- 実験一覧の検証はノートPCで可能とREADMEに記載されています。モデル修復・生成にはLinuxとNVIDIA CUDA GPUが必要で、提供実験ではA100・GPUメモリ40 GBを報告しています。チェックポイントや生成結果の保存用ディスク容量も必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、Python 3.11の仮想環境を作成して基本依存をインストール後、`run_treeising --config configs/qwen35_0.8b.yaml --list`を実行します。モデル修復・生成を行う場合は、README記載のLinux/CUDA環境で`python -m pip install -e ".[reproduce]" -c requirements-reproduce.txt`を実行し、PyTorch・vLLMのimportとCUDA利用可否を確認します。主なSA修復は、まず`--only models,data,splits,check_data`、続いて`--only practice_answers,statistics,layer_scan,treeising_sa`を指定して実行します。

## 変更履歴

- 2026-12-05: 初回登録
