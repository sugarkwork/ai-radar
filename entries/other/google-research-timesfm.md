---
name: "TimesFM"
genre: "other"
url: "https://github.com/google-research/timesfm"
repo: "google-research/timesfm"
license: "Apache-2.0"
stars: 35716
language: "Python"
created: "2024-04-29"
updated: "2026-11-13"
forks: 3513
open_issues: 248
commits_30d: 50
commit_cadence: "daily"
commits_90d: 100
size_kb: 4283
archived: false
flags: ["unverified"]
risk_notes: "TimesFM 3.0のダウンロード済み重みは非商用・非本番利用に限定される。商用・本番利用は、認可されたGoogle Cloudサービス経由で許可されるとREADMEに記載。コードと2.5までの重みはApache-2.0。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/bkdgiffug/status/2120023647192584543"]
fetched_at: "2026-11-27T05:33:20.394207+00:00"
---

# TimesFM

> 出典の確認日時: 2026-11-27 05:32 UTC ～ 2026-11-27 05:33 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- 時系列データの予測を行う基盤モデル。READMEのTimesFM 3.0利用例では、異なる長さの単変量系列をまとめて予測し、点予測と分位点を取得する方法を示している。READMEは3.0について、多変量予測と過去のみ・過去および未来の共変量への対応も説明している。ベンチマーク順位や性能の記述はREADMEによる報告で、ここでは独立に検証していない。

## 目的・背景

- Google Researchが開発した、時系列予測向けの事前学習済み基盤モデル。READMEによると、この公開版はGoogleが公式サポートする製品ではない。

## 依存関係

- READMEにはPyTorchバックエンド用の `timesfm[torch]` と、Apple silicon向けのMLXバックエンド用 `timesfm[mlx]` の導入方法がある。MLXはPyTorch不要と記載されている。個別環境で必要となる依存バージョンはREADMEの提示範囲では確認できない。

## 実行条件

- READMEのTimesFM 3.0 PyTorch例は `google/timesfm-3.0-pytorch` チェックポイントと `device="cuda"` を指定している。Apple siliconではMLXバックエンドの例がある。利用可能なハードウェアや各環境での実行可否は個別に確認が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のPyTorch導入例は `pip install timesfm[torch]`。例では `TimesFM3Evaluator` と `ModelConfig(checkpoint_path="google/timesfm-3.0-pytorch", ...)` を使い、`predict_batch` に系列と予測期間を渡す。チェックポイントの利用条件はバージョンごとに確認する。

## 変更履歴

- 2026-12-05: 初回登録
