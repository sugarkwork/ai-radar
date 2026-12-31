---
name: "Kandinsky Video Super-Resolution"
genre: "video-gen"
url: "https://github.com/kandinskylab/kandinsky-video-sr"
repo: "kandinskylab/kandinsky-video-sr"
license: "MIT"
stars: 227
language: "Python"
created: "2026-10-05"
updated: "2026-12-26"
forks: 30
open_issues: 7
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 29
size_kb: 23129
archived: false
flags: ["unverified"]
risk_notes: "READMEではVSR 2.0の×4拡大について「SDから2K」と説明する一方、入力解像度の具体的な定義や一般的な画質改善の再現性は確認できない。16GB GPUでの実行可否は添付README本文で確認できず、投稿者の主張として扱う。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/kandinskylab_ai/status/2125906442813415510"]
fetched_at: "2026-12-31T11:04:18.526709+00:00"
---

# Kandinsky Video Super-Resolution

## 出来ること

- Kandinsky 6.0 VSR 2.0とDiffusersで動画を×2、×2.25、×4に超解像する。READMEには、CUDA対応PyTorchを使うDiffusersのPython例と、音声やフレームレート変換を扱う`kandy-sr` CLIの利用例がある。CLIは入力動画を最大361フレームまで処理し、フレームレート変換後に`1 + 8k`フレームへ調整する。

## 目的・背景

- READMEは2026-11-26の更新として、VSR 2.0がSDから2Kへの×4拡大を改善したと説明している。これはリポジトリ作者側の説明であり、独立した実測結果を示すものではない。

## 依存関係

- Diffusers例ではCUDA対応PyTorch、`diffusers>=0.42.0`、`transformers`、`accelerate`、`imageio`、`imageio-ffmpeg`を使う。CLIのGitHubインストール手順はPython 3.12〜3.14とGitを指定し、H100/H200向けにCUDA版に応じた`flash4`または`flash4-cu13` extraを案内している。

## 実行条件

- Diffusers例の入力条件は24 fpsかつ`1 + 4k`フレーム（例: 121フレーム）。蒸留モデルでは`num_inference_steps=2`を指定する。CLIはCUDAデバイスとHugging Face上のモデルバンドルを指定して動画を処理する。README本文は16GB GPUでの実行条件を示していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのDiffusers例に従い、依存パッケージをインストールし、`Kandinsky6SRPipeline.from_pretrained("kandinskylab/Kandinsky-6.0-VSR-2.0-distilled2steps-Diffusers", dtype=torch.bfloat16)`でパイプラインを読み込む。`enable_model_cpu_offload()`とattention設定を行い、`pipe(video=load_video("/path/to/lq.mp4"), resolution_scale=2, num_inference_steps=2, ...)`を実行して、`export_to_video`で結果を保存する。倍率は`resolution_scale`で2、2.25、4に設定できる。

## 変更履歴

- 2026-12-31: 初回登録
