---
name: "BVB: Benchmarking Agentic Video Understanding via Programmatic Reconstruction in Blender"
genre: "eval"
url: "https://github.com/yoloytang/BVB"
repo: "yoloytang/BVB"
license: "MIT"
stars: 130
language: "Python"
created: "2026-03-17"
updated: "2026-11-20"
forks: 9
open_issues: 3
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 65
size_kb: 1449606
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-11"
first_seen: "2026-12-11"
sources: ["https://x.com/dextune/status/2121264326388678664"]
fetched_at: "2026-12-11T19:35:02.132618+00:00"
---

# BVB: Benchmarking Agentic Video Understanding via Programmatic Reconstruction in Blender

## 出来ること

- 実世界の動画をアニメーション付きBlenderシーンとして再構成するエージェントを評価します。再構成結果は再度開いて編集・アニメーション・レンダリングできるBlenderプログラムとシーンです。288本の屋内動画、5,130件の時空間質問、51種類のエージェント構成を使用し、動画QAの回答保持と、固定された動画埋め込み空間での類似度を評価します。失敗した再構成も評価対象に残り、両指標で0点になります。

## 目的・背景

- READMEでは、動画についての質問応答だけでなく、動画の内容を永続的な3Dシーンとして構築する能力を測るベンチマークとして説明されています。外部アセットライブラリを使わず、Blenderのプリミティブと演算子から形状を作ります。

## 依存関係

- README記載の実行要件はPython 3.10以降、Docker、ffmpeg/ffprobeです。Stage 2のレンダリングにはホスト側のBlender、Latent SimilarityのエンコードにはGPUが必要です。入力動画はVSI-Benchから別途取得します。

## 実行条件

- Stage 1はBlender 4.2のDockerサンドボックスで実行し、エージェントが使うツールはbashとframesです。再構成のAPI利用には、利用プロバイダーが要求するAPIキーが必要です。評価は再構成エージェントとは別に実行し、レンダリング後にDual VQAと固定V-JEPA 2.1エンコーダーによる類似度を計算します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、VSI-Benchの動画を指定されたarkitscenes、scannet、scannetppのディレクトリ構成で用意します。次にsandboxディレクトリでDockerイメージをビルドし、Python仮想環境を作成してrequirementsをインストールします。APIキーを設定し、`run_agent.py --model gpt-6-astra --reasoning high --output results/run_001 --cost-limit 3.0 --limit 5`で5シーンの試行を実行します。全288シーンを実行する場合は`--limit`を外します。続いて`eval/batch_render_camera.py --run results/run_001 --num-frames 64 --resume`でカメラレンダーを作成し、採点は`eval/README.md`の手順に従います。

## 変更履歴

- 2026-12-11: 初回登録
