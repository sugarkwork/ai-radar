---
name: "NVIDIA Structured Data Models"
genre: "model-serving"
url: "https://github.com/NVIDIA/structured-data-models"
repo: "NVIDIA/structured-data-models"
license: "Apache-2.0"
language: "Python"
archived: false
flags: ["unverified"]
risk_notes: "READMEは、取得・利用される外部資料や個別配布のモデル資産が別の条件・ライセンスに従うと説明している。各資産の条件は個別に確認が必要。"
stars: 527
forks: 58
open_issues: 63
size_kb: 49535
created: "2026-06-15"
updated: "2026-11-24"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/crazyMLguy/status/2124736078242607294"]
fetched_at: "2026-11-24T07:27:19.992821+00:00"
---

# NVIDIA Structured Data Models

> 出典の確認日時: 2026-11-24 07:26 UTC ～ 2026-11-24 07:27 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- 構造化データ向けの基盤モデル実装、数値・カテゴリ・日時・テキスト・リレーショナルデータ用のPyTorch互換テンソル型、GPU対応の前処理・後処理、合成学習データ生成を提供する。表形式、リレーショナル、時系列予測、時系列異常検知のモデル群が記載されている。

## 目的・背景

- 構造化データのモデル群を統一インターフェース上で扱えるGPUネイティブのライブラリとして説明されている。

## 依存関係

- README記載の最低要件はPython 3.11以降、PyTorch 2.7以降。CUDA利用時は、データフレーム形式の操作をGPU上で行いデータ移動を避けるため、cudfの追加を推奨している。

## 実行条件

- READMEの例ではCUDAデバイスを指定してデータをテンソル化し、モデルの推論を行う。モデル資産の取得や利用には個別の条件・ライセンスが適用される場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install structured-data-models` でインストール。READMEの例では `sdm.TableTensor.from_pandas(..., device="cuda")` で表データを変換し、`sdm.models.KumoTabular(device="cuda")` でモデルを利用する。

## 変更履歴

- 2026-12-05: 初回登録
