---
name: "Seed-VC"
genre: "tts-audio"
url: "https://github.com/Plachtaa/seed-vc"
repo: "Plachtaa/seed-vc"
license: "GPL-3.0"
stars: 3912
language: "Python"
created: "2024-09-03"
updated: "2025-04-20"
forks: 628
open_issues: 94
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 67867
archived: true
flags: ["unverified"]
risk_notes: "READMEの遅延・品質・速度は作者の説明であり、利用環境別の性能は未確認。モデル重みの利用条件は添付READMEでは確認できない。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/AKhomssi/status/2135543159413178590"]
fetched_at: "2026-12-23T11:52:31.292457+00:00"
---

# Seed-VC

## 出来ること

- 参照音声を使ったゼロショット音声変換、リアルタイム変換、歌声変換を提供すると作者は説明している。V2では声質に加えてアクセントや感情の変換を指定できる。

## 目的・背景

- ゲームのカットシーンなどで、既存の発話や歌唱の声質を参照音声に合わせて変換する用途。作者によれば、学習なしで1〜30秒の参照音声を利用できる。

## 依存関係

- Windows/Linuxでは requirements.txt、Apple Silicon Macでは requirements-mac.txt を使用する。初回推論時にモデル重みをHugging Faceから自動取得する。WindowsのV2では triton-windows==3.2.0.post13 が任意の高速化用依存関係として案内されている。

## 実行条件

- 推奨Python 3.10。Windows、Apple Silicon Mac、Linuxを想定。歌声変換では f0-condition を True にする。作者が示すリアルタイム遅延はアルゴリズム約300ms、デバイス側約100ms。必要なGPUメモリは添付READMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのディレクトリで依存関係を導入する。Windows/Linuxでは `pip install -r requirements.txt`、Apple Siliconでは `pip install -r requirements-mac.txt` を使用する。入力音声と参照音声を用意し、`python inference.py --source source.wav --target reference.wav --output output` を実行する。Web UIは `python app_vc.py` で起動する。V2のCLIには `inference_v2.py` を使用する。

## 変更履歴

- 2026-12-23: 初回登録
