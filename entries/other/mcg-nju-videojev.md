---
name: "VideoJev"
genre: "other"
url: "https://github.com/MCG-NJU/VideoJev"
flags: ["unverified"]
risk_notes: "README記載のベンチマーク順位・性能結果はリポジトリ側の報告として扱い、独立した再検証結果とは区別してください。"
repo: "MCG-NJU/VideoJev"
stars: 335
forks: 15
open_issues: 0
size_kb: 104389
language: "Python"
created: "2026-10-08"
updated: "2026-10-18"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 41
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2135367434991272407"]
fetched_at: "2026-12-22T17:28:54.790101+00:00"
---

# VideoJev

## 出来ること

- 動画に対する時間的グラウンディングと選択式質問応答を、文章生成ではなく候補の直接スコアリングで行うとREADMEは説明しています。グラウンディングは時間区間とフレームごとの確率、選択式QAは選択肢ごとの確率と回答を出力します。READMEはベンチマーク順位も掲載していますが、ここではリポジトリ側の報告です。

## 目的・背景

- READMEでは「System One Model for Video Understanding and Interaction」と説明されています。VideoJev-4BとVideoJev-35B-A3Bのチェックポイントおよび使用例へのリンクがあります。

## 依存関係

- README記載の環境はPython 3.12、PyTorch 2.8、CUDA 12.8、Triton 3.4、FlashAttention 2、causal-conv1dです。依存パッケージをインストールし、`source scripts/env.sh`を実行します。35Bの学習にはXTunerと、コンパイル済みのgrouped-GEMM/token-permutation拡張も必要とされています。

## 実行条件

- READMEの推論例はCUDAデバイス`cuda:0`、bfloat16、FlashAttention 2を指定しています。4BモデルではHugging Face Hubからプロセッサとモデルを読み込み、モデルの`prepare_for_inference()`後に動画と質問を渡します。基盤モデルを所定の`models/`ディレクトリに置くか、`VIDEOJEV_BASE_4B`または`VIDEOJEV_BASE_35B`を設定する手順も記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの10秒デモ例では、`hf_hub_download`で固定revisionの`eating_spaghetti.mp4`を取得し、`AutoProcessor.from_pretrained("ZhuYuhan/VideoJev-4B", trust_remote_code=True)`と`AutoModel.from_pretrained(...)`で4Bモデルを読み込みます。質問リストに`task: "grounding"`または`task: "choice"`を指定し、`model.predict_video(processor, video, questions, fps=2.0, max_frames=2048, context=8192)`を実行して結果を表示します。これはREADME掲載の手順です。

## 変更履歴

- 2026-12-22: 初回登録
