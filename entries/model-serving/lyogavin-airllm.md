---
name: "AirLLM"
genre: "model-serving"
url: "https://github.com/lyogavin/airllm"
repo: "lyogavin/airllm"
license: "Apache-2.0"
stars: 44654
language: "Jupyter Notebook"
created: "2023-06-12"
updated: "2026-12-27"
forks: 4626
open_issues: 172
commits_30d: 30
commit_cadence: "daily"
commits_90d: 100
size_kb: 20839
archived: false
flags: ["unverified"]
risk_notes: "READMEは低VRAMでの大規模モデル実行や速度・精度に関する効果を主張していますが、この候補では独立検証していません。必要ディスク容量はモデルごとに異なり、推論前にモデルをレイヤー単位で分割保存するため、十分な空き容量が必要です。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/mingzi206/status/2124849485637664928"]
fetched_at: "2026-12-27T12:41:43.612238+00:00"
---

# AirLLM

## 出来ること

- Hugging FaceのモデルIDまたはローカルパスを指定してモデルを読み込み、Transformersに似た方法で推論を実行するPythonパッケージ。READMEにはAutoModelを使い、入力トークンを生成処理に渡して出力をデコードする手順がある。

## 目的・背景

- モデルをレイヤー単位で扱い、推論時のメモリ使用量を抑えることを目的としている。READMEは大規模モデルを少ないGPUメモリで実行できると説明しているが、記載されたVRAM値や速度・精度の効果は独立検証されていない。

## 依存関係

- READMEの基本導入手順は `pip install airllm`。例ではPyTorchテンソル、モデルのtokenizerとgenerateを使用する。追加の依存関係や環境条件はREADMEの提示部分だけでは確定できない。

## 実行条件

- 推論前に元モデルをレイヤー単位に分割してHugging Faceキャッシュへ保存するため、十分な空きディスク容量が必要。READMEにはモデルIDまたはローカルパスを指定する例がある。GPU・OSなどの一般的な必須条件は提示されたREADME記載から確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install airllm` を実行する。
2. `from airllm import AutoModel` を読み込み、`model = AutoModel.from_pretrained("Qwen/Qwen3-32B")` のようにモデルIDを指定する。
3. tokenizerで入力をトークン化し、`model.generate(...)` で生成、tokenizerで出力をデコードする。モデルの分割保存に必要なキャッシュ容量を事前に確保する。

## 変更履歴

- 2026-12-27: 初回登録
