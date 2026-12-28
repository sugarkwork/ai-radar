---
name: "Uni³Sim"
genre: "model-serving"
url: "https://github.com/thu-nics/uni3sim"
flags: ["unverified"]
risk_notes: "投稿にあるTTFT・TPOT・スループットの誤差値や、A800・C500・Ascend 910Bなどでの検証結果は、添付READMEでは確認できません。READMEが説明するCPU実行例は合成例で、ハードウェア精度の評価とは別です。"
repo: "thu-nics/uni3sim"
stars: 202
forks: 31
open_issues: 1
size_kb: 15167
language: "Python"
created: "2026-11-11"
updated: "2026-12-16"
archived: false
license: "Apache-2.0"
commits_30d: 1
commits_90d: 6
commit_cadence: "monthly"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/NFT_Chen/status/2125510229937082376"]
fetched_at: "2026-12-28T19:14:19.061179+00:00"
---

# Uni³Sim

## 出来ること

- vLLMとSGLangの経路を通じたバッチ処理・スケジューリング・並列実行をモデル化し、計算、メモリ転送、通信を共通の時間軸で扱う。ハードウェア仕様と独立したマイクロベンチマークを使って、アクセラレータやメモリシステムの設計を比較できるとREADMEは説明しています。

## 目的・背景

- LLM推論のレイテンシとスループットを、フレームワークの実行モデルと計算・メモリ・インターコネクトの分析モデルを組み合わせて予測し、ワークロード、並列化、ハードウェア選択がシステム全体に与える影響を調べるためのプロジェクトです。

## 依存関係

- README記載の前提条件はLinux、Python 3.10以降、Git LFS、Cコンパイラです。Quickstartではサブモジュール付きclone、Git LFSの取得、`requirements-reports.txt`のインストール、Cコードの共有ライブラリ化を行います。

## 実行条件

- READMEの例はCPUで実行でき、モデル重みやGPUは不要とされています。合成CPU例は実行とレポート生成の確認用で、ハードウェア精度の評価とは別です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstartに従ってリポジトリとGit LFSデータを取得し、仮想環境を作成して`requirements-reports.txt`をインストール、`build/lru_sim.so`をコンパイルします。Servingタイムラインの合成CPU例は`python scripts/experiments/run_serving_experiments.py --manifest configs/evaluation/experiments/cpu_qwen3_conformance_example.json --run-dir experiment_logs/serving/demo --cpu-run`で実行し、`experiment_logs/serving/demo/conformance/result.html`を開きます。

## 変更履歴

- 2026-12-28: 初回登録
