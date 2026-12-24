---
name: "MiniMax H3 Accelerator for ComfyUI"
genre: "video-gen"
url: "https://github.com/skolastick/ComfyUI-MiniMaxH3-Accelerator"
repo: "skolastick/ComfyUI-MiniMaxH3-Accelerator"
stars: 80
forks: 9
open_issues: 3
size_kb: 18990
language: "Python"
created: "2026-12-15"
updated: "2026-12-16"
archived: false
license: "MIT"
commits_30d: 5
commits_90d: 5
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/mapte_fireball/status/2133833061431128152"]
fetched_at: "2026-12-24T18:43:38.502543+00:00"
---

# MiniMax H3 Accelerator for ComfyUI

## 出来ること

- ComfyUIでMiniMax H3を使う際、Residual Forecastで先行ステップを使って動画・音声の更新を予測し、モデル呼び出しを省略する。Reference Cacheは参照画像・動画・音声の計算を再利用する。Balanced、Max Speed、Reference Cache Onlyの設定がある。READMEはRTX 3090 Tiでの比較として、テキスト動画20ステップではStock H3 148.0秒、Balanced 81.8秒、Max Speed 87.8秒などを掲載している。これはREADMEに記載された各設定1回の計測値で、性能の一般化は確認されていない。

## 目的・背景

- MiniMax H3の動画・画像サンプリング時間を短縮するためのComfyUIノードとして公開されている。READMEによると、Residual Forecastはテキストプロンプトだけでもモデル呼び出しを省略でき、Reference Cacheは参照素材に関する計算を再利用する。

## 依存関係

- Reference CacheにはCUDAとComfy Kitchenが必要。READMEでは、ノードがComfyUIのattention設定（PyTorch attentionを含む）を使うとしている。

## 実行条件

- ネイティブのH3サポートがあるComfyUIが必要。Reference Cacheが利用できない場合、Reference Cache Onlyは機能しない。BalancedとMax Speedは引き続きステップを省略できる。6ステップ以下のスケジュールでは全プリセットが全ステップを実行するため、6ステップのテキストから画像生成ではノードをバイパスするようREADMEが案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUIフォルダで `git clone https://github.com/skolastick/ComfyUI-MiniMaxH3-Accelerator.git custom_nodes/ComfyUI-MiniMaxH3-Accelerator` を実行し、ComfyUIを再起動する。ワークフローではLoRAなどのモデルパッチの後にノードを追加し、MODEL出力をguiderまたはsampler、およびモデルを使うschedulerに接続する。まずBalancedを試し、下書きにはMax Speed、大きな参照素材で全ステップを保ちたい場合はReference Cache Onlyを選ぶ。

## 変更履歴

- 2026-12-24: 初回登録
