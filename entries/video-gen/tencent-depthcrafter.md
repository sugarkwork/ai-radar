---
name: "DepthCrafter"
genre: "video-gen"
url: "https://github.com/Tencent/DepthCrafter"
flags: ["unverified"]
risk_notes: "READMEは商用ライセンスの問い合わせ先を案内しているが、具体的な利用許諾条件は添付資料から確定できない。 GitHub APIでライセンスを確認できていません。"
repo: "Tencent/DepthCrafter"
stars: 1602
forks: 90
open_issues: 11
size_kb: 141
language: "Python"
created: "2024-09-04"
updated: "2025-11-30"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2134514136369574383"]
fetched_at: "2026-12-21T09:38:52.014200+00:00"
---

# DepthCrafter

## 出来ること

- RGB動画から細部を含む深度系列を推定する。READMEによるとカメラ姿勢やオプティカルフローの入力は不要。EXR出力にも対応する。作者は高解像度と低解像度の推論速度をA100上で報告している。

## 目的・背景

- 動画の隣接フレーム間で深度の一貫性を保つことを目的とする。CVPR 2025 HighlightとしてREADMEに掲載され、論文は https://arxiv.org/abs/2409.02095 。

## 依存関係

- READMEの導入手順はGit、uv、Pythonを使用する。モデル配布先は https://huggingface.co/tencent/DepthCrafter 。

## 実行条件

- READMEでは1024×576の高解像度推論にGPUメモリ約26GB、512×256の低解像度推論に約9GBを目安としている。仮想環境の有効化例はUnix系シェル向け。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、リポジトリを取得して依存関係を導入する。
```bash
git clone https://github.com/Tencent/DepthCrafter.git
cd DepthCrafter
uv venv
source .venv/bin/activate
uv sync
uv pip list
python run.py --video-path examples/example_01.mp4
```
低解像度では末尾に `--max-res 512` を指定する。

## 変更履歴

- 2026-12-22: 初回登録
