---
name: "Video-Coder"
genre: "video-gen"
url: "https://github.com/CYWang735/Video-Coder"
flags: ["unverified"]
risk_notes: "ライセンスはGitHubメタデータで unknown。READMEからライセンス条件は確認できない。 GitHub APIでライセンスを確認できていません。"
repo: "CYWang735/Video-Coder"
stars: 97
forks: 3
open_issues: 4
size_kb: 45770
language: "Python"
created: "2026-11-02"
updated: "2026-11-13"
archived: false
license: "unknown"
commits_30d: 86
commits_90d: 86
commit_cadence: "daily"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/Machinedelusion/status/2119916188868415970"]
fetched_at: "2026-11-26T03:15:06.675094+00:00"
---

# Video-Coder

> 出典の確認日時: 2026-11-26 03:14 UTC ～ 2026-11-26 03:15 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Blender Pythonプログラムを自動生成・実行して動的な3Dシーンを構築し、下流の動画生成器に渡すドラフト動画をレンダリングするエージェント。READMEではMiniMax-H3を使った最終動画生成と、他の動画生成器への変更方法も説明している。

## 目的・背景

- 動画生成器に明示的な構造・動きの手がかりを与えるため、オブジェクト配置、動作、カメラ制御を含むドラフト動画を生成する。学習ではコード実行、3Dシーン描画、実行フィードバックを統合したHarnessを使い、SFTとエージェント型RLを行う構成。

## 依存関係

- README記載の手順では、SFT環境にPython 3.12とms-swift、RL環境にPython 3.12とuni-agentの環境セットアップを使う。RL用HarnessはApptainerサンドボックスで動かし、Blenderイメージとmini-swe-agentツールディレクトリを用意する。例示構成ではQwen3.5-9B、MiniMax-H3、SGLang、DashScopeのVLM判定を使用する。

## 実行条件

- READMEのSFT例は128kコンテキスト、シーケンス並列数4で、1ノード・H100 GPU 4基を使用。RL学習例は2ノード合計H100 GPU 8基に加え、MiniMax-H3サーバーごとにGPU 4基を使用。DashScope APIキーが必要な例があり、複数ノードではデータ、チェックポイント、共有ディレクトリを各ノードから参照できるストレージに置く。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の推論例では、プロンプトを `[{"id": ..., "prompt": ...}]` 形式で用意し、Video-Coder Harnessとサンドボックスを準備して `MODEL_PATH`、`DATA`、`OUT` を指定し `bash examples/video_coder/inference/run_inference.sh` を実行する。各ドラフト動画は `drafts/<id>/render.mp4` に、レンダリング用Blenderスクリプトは `drafts/<id>/main.py` に出力される。続けてMiniMax-H3サーバーを起動し、`bash run_batch.sh <h3_manifest.jsonl> <出力先>` で最終動画を生成する。

## 変更履歴

- 2026-12-05: 初回登録
