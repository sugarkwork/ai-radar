---
name: "H3 Audio Retake Studio"
genre: "tts-audio"
url: "https://github.com/Nebuluss/H3-AudioRetake-studio"
flags: ["unverified"]
risk_notes: "実験的ソフトウェア。READMEによると顔の変形や生成アーティファクトが発生しうる。各モデル・外部ノードには個別の利用条件がある。"
repo: "Nebuluss/H3-AudioRetake-studio"
stars: 34
forks: 7
open_issues: 1
size_kb: 100831
language: "Python"
created: "2026-10-31"
updated: "2026-12-12"
archived: false
license: "MIT"
commits_30d: 5
commits_90d: 12
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2121543669396439174"]
fetched_at: "2026-12-21T07:27:03.643899+00:00"
---

# H3 Audio Retake Studio

## 出来ること

- 波形から区間を選び、音声テイクを生成・インポートし、話者と口を指定して修復結果を比較、動画全体を出力する。音声のみの差し替え、元音声に合わせた口形修復、選択したテイクに合わせた修復、音声の遅延・ドリフト補正を選択できる。

## 目的・背景

- ComfyUIとMiniMax H3を使うローカルのブラウザー向け修復スタジオ。READMEでは操作ごとに個別のグラフを組まずにComfyUIジョブを制御できると説明している。生成語句、顔、口形、色、遷移は目視・試聴で確認する必要がある。

## 依存関係

- 動作するMiniMax H3環境を備えたComfyUI、ComfyUI-H3-Motion-Context-MultiRef、ComfyUI-H3-FaceRefine、ComfyUI-VideoHelperSuite、FFmpeg、FFprobeが必要。顔追跡と任意の色合わせにはOpenCV、NumPy、FaceRefineの依存関係を使用する。H3 Ref2VA、Qwen H3 text encoder、H3 video/audio VAE、Pika H3 Flex Ref2VA LoRAは別途用意する。

## 実行条件

- READMEではComfyUIとブラウザーを同一マシンで使用したと記載。FFmpegとFFprobeをComfyUIプロセスのPATHに配置する。同期レビューはCPUでローカル実行し、入力は最大512 MiB、スキャンは最大10分・72,000フレーム。GPU・VRAM要件は添付READMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ComfyUIと動作するMiniMax H3環境を用意する。
2. ComfyUI/custom_nodesで `git clone https://github.com/Nebuluss/H3-AudioRetake-studio.git` を実行し、指定の3ノードパックと依存関係を導入する。
3. FFmpeg、FFprobeをPATHに追加し、必要なPython依存関係とモデルを配置する。
4. ComfyUIを再起動し、スタジオのH3 model setupで実際のモデル名を指定する。
5. Sync reviewで動画をスキャンし、対象区間を確認して修復モードを選ぶ。出力前に音声と口形を比較する。

## 変更履歴

- 2026-12-22: 初回登録
