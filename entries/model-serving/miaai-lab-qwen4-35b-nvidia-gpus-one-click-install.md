---
name: "Qwen4-35B-A3B NVIDIA GPU one-click install"
genre: "model-serving"
url: "https://github.com/MiaAI-Lab/Qwen4-35B-NVIDIA-GPUs-one-click-install"
repo: "MiaAI-Lab/Qwen4-35B-NVIDIA-GPUs-one-click-install"
license: "MIT"
stars: 69
language: "Python"
created: "2026-12-06"
updated: "2026-12-07"
forks: 5
open_issues: 2
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 730
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-09"
first_seen: "2026-12-09"
sources: ["https://x.com/MiaAI_lab/status/2129960891395219953"]
fetched_at: "2026-12-09T03:54:04.802222+00:00"
---

# Qwen4-35B-A3B NVIDIA GPU one-click install

## 出来ること

- READMEによると、Qwen/Qwen4-35B-A3BのEXL3量子化モデルを単一のNVIDIA GPUで提供するキット。GPUのVRAMに合わせて量子化モデルを選び、OpenAI互換エンドポイントとチャットUIを起動する構成。Windows/Linux対応と記載されている。

## 目的・背景

- READMEは、コンシューマー向けNVIDIA GPUでモデルを動かすサービングキットとして説明している。品質や速度の実機評価は記載内容から独立に確認していない。

## 依存関係

- README記載の前提は、NVIDIA GPU（VRAM 12 GB以上、compute capability 7.5以上）、ドライバー570以上、64-bit Python 3.11以上、Node 22.19以上。CUDA Toolkit、Visual Studio Build Tools、Gitは不要と説明されている。

## 実行条件

- README記載では、量子化モデルあたり53.2–61.9 GBのディスク容量に加え、Python環境とPyTorch用に数GBが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Windows: `windows\\START-HERE.bat`を実行してセットアップし、以後は`windows\\start.bat`で起動。Linux: キットのルートから`./linux/setup.sh`を実行してセットアップし、`./linux/start.sh`で起動。Linuxで実行権限がない場合は`bash linux/setup.sh`を使う。詳細な停止・設定・トラブルシューティングはREADMEを参照。

## 変更履歴

- 2026-12-09: 初回登録
