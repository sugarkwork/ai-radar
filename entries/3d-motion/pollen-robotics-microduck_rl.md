---
name: "Microduck RL"
genre: "3d-motion"
url: "https://github.com/pollen-robotics/microduck_rl"
repo: "pollen-robotics/microduck_rl"
license: "Apache-2.0"
stars: 3110
language: "Python"
created: "2025-12-06"
updated: "2026-12-16"
forks: 779
open_issues: 70
commits_30d: 35
commit_cadence: "daily"
commits_90d: 68
size_kb: 71079
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿文はコードをRustと述べるが、候補リポジトリの検出言語はPython。投稿文のサーボ数15に対し、READMEは14 servo jointsと記載。 READMEの機能説明と手順は作者側の記載で、実機での動作や再現性は独立確認していない。投稿文はコードをRustと説明しているが、リポジトリの検出言語はPython。READMEでは各サーボ関節を14と記載しており、投稿文の「15個のサーボ」と一致しない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/bkdgiffug/status/2130619969398608131"]
fetched_at: "2026-12-28T14:40:35.308168+00:00"
---

# Microduck RL

## 出来ること

- MicroDuck用のMuJoCo Warpベースの強化学習環境で、PPOによる歩行、転倒からの復帰、起立・着座、地面への接触、ボールキック、前転、ローラー移動などのポリシーを学習する手順を提供。学習済みポリシーをONNXに書き出し、CPU版MuJoCoでキーボード操作による推論を行う手順もREADMEに記載されている。これらはREADMEの説明であり、独立した動作確認はしていない。

## 目的・背景

- READMEによると、約800 g・約25 cmの二足ロボットMicroDuck向けに、シミュレーションで学習したポリシーをONNXで書き出し、実機ランタイムへ展開するための学習環境を提供する。BAMアクチュエータモデル、ドメインランダム化、バックラッシュのシミュレーションを含むとしている。

## 依存関係

- READMEに記載された主な依存・前提はCUDA対応GPU、uv、MuJoCo Warpを使う学習環境。Hugging Face Jobsを使う場合の手順は別途`scripts/hf/README.md`を参照するよう案内されている。依存関係の全一覧はここでは確認できていない。

## 実行条件

- READMEでは学習にCUDA GPUが必要とされている。ARM環境で初回に`uv sync`する場合、CUDA wheelの取得が長引くことがあり、`UV_HTTP_TIMEOUT=600`の設定例が示されている。GPUがない場合は`--hf-jobs`でHugging Face Jobsを使う方法が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstartに従い、リポジトリをcloneして`cd microduck_rl`。歩行ポリシーは`uv run train Mjlab-Velocity-Flat-MicroDuck --env.scene.num-envs 4096`で学習する例がある。学習済みポリシーは`uv run scripts/export.py Mjlab-Velocity-Flat-MicroDuck --wandb-run-path <...>`でONNXに書き出し、`uv run scripts/infer_policy.py --walking output.onnx`でCPU MuJoCo推論を行う。macOSではREADMEが`mjpython`経由の起動例を案内している。

## 変更履歴

- 2026-12-28: 初回登録
