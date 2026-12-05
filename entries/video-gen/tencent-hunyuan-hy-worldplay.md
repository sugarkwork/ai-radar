---
name: "HY-World 1.5 (WorldPlay)"
genre: "video-gen"
url: "https://github.com/Tencent-Hunyuan/HY-WorldPlay"
repo: "Tencent-Hunyuan/HY-WorldPlay"
license: "unknown"
stars: 1633
language: "Python"
created: "2025-12-10"
updated: "2026-06-10"
forks: 146
open_issues: 29
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 37806
archived: false
flags: ["unverified"]
risk_notes: "READMEのGPUメモリ値は記載値であり、この精査では独立実測していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/heyrimsha/status/2124818450749239640"]
fetched_at: "2026-11-24T00:30:01.683878+00:00"
---

# HY-World 1.5 (WorldPlay)

> 出典の確認日時: 2026-11-24 00:29 UTC ～ 2026-11-24 00:30 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- 画像またはテキストで表した世界を入力し、ユーザーの操作に応じた動画フレームを逐次生成する世界モデル。READMEは、各生成チャンクを16フレームとし、過去チャンクから文脈メモリを再構成して長期的な時間・幾何的一貫性を保つ設計と説明している。

## 目的・背景

- READMEによれば、HY-World 1.0のオフライン生成の長さやリアルタイム操作の不足に対し、WorldPlayはストリーミング動画拡散モデルで対話的な世界モデリングを目指す。READMEは24 FPSでの長時間ストリーミング生成を主張しているが、ここでは独立実測していない。

## 依存関係

- README記載の導入手順はPython 3.10のconda環境とrequirements.txtを使用する。CUDA対応のNVIDIA GPUが必要。WANパイプラインではSageAttentionが必須、HunyuanVideoパイプラインでは任意とされる。

## 実行条件

- README記載のGPUメモリ目安は、HunyuanVideo1.5ベースの125フレーム推論でsp=8が28GB、sp=4が34GB、sp=1が72GB、学習でsp=8が60GB。実行にはモデルチェックポイント等の取得も必要とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに従い、condaでPython 3.10環境を作成して有効化し、`pip install -r requirements.txt`を実行する。必要なAttentionライブラリを導入し、必要モデルを取得後、READMEの推論設定でモデルパス、モデル選択、入力とカメラ軌道を指定して推論を実行する。

## 変更履歴

- 2026-12-05: 初回登録
