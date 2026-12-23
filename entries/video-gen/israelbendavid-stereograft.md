---
name: "StereoGraft"
genre: "video-gen"
url: "https://github.com/IsraelBenDavid/StereoGraft"
repo: "IsraelBenDavid/StereoGraft"
stars: 32
forks: 1
open_issues: 0
size_kb: 7411
language: "Python"
created: "2026-12-17"
updated: "2026-12-18"
archived: false
license: "MIT"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/Machinedelusion/status/2134011566878314498"]
fetched_at: "2026-12-23T09:39:59.878587+00:00"
---

# StereoGraft

## 出来ること

- READMEによると、学習済みのWan 2.1 T2V-1.3BまたはLTX-2.3（22B）を用いて、テキストからステレオ動画を生成し、既存動画をステレオ化できる。赤青アナグリフとサイドバイサイドの作例を案内している。

## 目的・背景

- モデルの重みや層を変更せず、Depth Anything 3の深度推定を利用して左視点から右視点の潜在表現を生成する。既存動画では固定点Euler逆変換で左視点の軌道を復元する。

## 依存関係

- Depth Anything 3と対応する動画モデルの重みが必要。WanとLTXではライブラリ構成が異なるため、Python環境を分ける。

## 実行条件

- Linux、CUDA 12.8対応ドライバーを備えたNVIDIA GPUが必要。Python 3.11で検証され、パッケージは3.12も許容する。README記載の重み容量はWan構成約31 GB、LTX構成約72 GB。作者の測定ではWanはL40S 1台、LTXはL40S 2台を使用。LTXの80 GB GPU単体動作は未検証とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリ直下でWan用の環境を作成し、依存関係と本体をインストールする。
```bash
python3.11 -m venv .venv-wan && source .venv-wan/bin/activate
pip install -r requirements-wan.txt
pip install --no-deps -e .
```
LTX用には別のシェルまたは環境で `.venv-ltx` を作成する。取得済みREADMEはLTXのインストール記述の途中で終了しており、生成コマンドは確認できない。

## 変更履歴

- 2026-12-23: 初回登録
