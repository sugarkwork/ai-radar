---
name: "FastFrames-S-MLX"
genre: "video-gen"
url: "https://huggingface.co/pratikgx/FastFrames-S-MLX"
model: "pratikgx/FastFrames-S-MLX"
license: "mit"
downloads: 0
likes: 4
created: "2026-11-18"
updated: "2026-11-18"
flags: []
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2123400902237405276"]
fetched_at: "2026-12-25T03:03:24Z"
---

# FastFrames-S-MLX

## 出来ること

- AppleのFastFrames-S（1.3B）のテキスト動画生成推論をApple Silicon上で実行する非公式MLX移植。READMEでは標準出力を832×480、81フレーム、16 fps（約5秒）と説明している。重みは実行時に取得し、メモリ上でMLX用に変換する。FastFrames-L、LingBotのカメラ操作デモ、学習機能は未実装。

## 目的・背景

- 作者はCUDA向けの公式実装をApple Siliconで利用できるよう、MLXカーネルと重みのレイアウト変換を実装した。公式Apple実装はLinux x86-64、NVIDIA GPU、CUDA 12.8対応ドライバを要求する。作者の報告では64 GB M5 Pro Mac miniで1回の生成に30.4秒、ロード込み35.9秒を要した。MLX割り当てピーク22.93 GBとプロセスRSSピーク30.37 GBは異なる指標。単一seedの結果であり、CUDA版との生成映像の並列比較は未実施。

## 収録ファイル

- 推論用Pythonパッケージfastframes_mlx、生成サンプルexamples/corgi.mp4、移植・CPU比較テストの説明docs/port-notes.md、ライセンス関連文書を収録。変換済みモデル重みは配布していない。ベンチマークのログと動画は別のデータセットpratikgx/fastframes-s-m5-pro-mac-mini-benchで公開されている。

## 実行条件

- Apple Silicon Mac、Python 3.12、FFmpegが必要。READMEはuvによる環境構築を案内する。初回生成時にApple/FastFrames-S、Causal-Forcingの生成器、Wan2.1のumT5エンコーダ等を取得する。README記載のumT5重みだけで約11 GB。取得元が認証を要求する場合はHugging Faceへのログインが必要。作者の64 GB機での結果は最低必要メモリを示すものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布READMEの手順では、FFmpegを導入し、uv venv --python 3.12で仮想環境を作成して有効化し、リポジトリ直下でuv pip install -e .を実行する。生成例は python -m fastframes_mlx.generate --prompt "A corgi surfing a wave at sunset" --out clip.mp4 --seed 0。重みを取得せず小さなランダムネットワークを試すには --smoke、Wan VAEを使うには --decoder vae を指定する。--bits 4 / 8 は作者が未検証と明記している。

## 変更履歴

- 2026-12-25: 初回登録
