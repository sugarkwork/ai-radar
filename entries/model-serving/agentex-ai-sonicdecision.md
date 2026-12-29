---
name: "SonicDecision"
genre: "model-serving"
url: "https://github.com/agentex-ai/SonicDecision"
repo: "agentex-ai/SonicDecision"
license: "unknown"
stars: 483
language: "Python"
created: "2026-12-20"
updated: "2026-12-28"
forks: 30
open_issues: 0
commits_30d: 40
commit_cadence: "daily"
commits_90d: 40
size_kb: 4107
archived: false
flags: ["unverified"]
risk_notes: "README記載の性能・精度・ベンチマーク結果は作者側の報告で、独立実測は未確認。READMEの提供範囲に実行手順・依存関係・対応OSの記載が確認できないため、再現条件は不明。READMEにはApache 2.0のバッジがある一方、GitHub APIのライセンス判定はunknownで、ライセンス本文は確認できていない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/GitTrend0x/status/2137541824734503287"]
fetched_at: "2026-12-29T01:47:46.428966+00:00"
---

# SonicDecision

## 出来ること

- READMEによると、Nano／Pro／Ultraの3段階の意思決定ルーティングモデルと、System-2へのエスカレーション構成を提供する。候補選択肢ごとの確率を出力し、作者は自前環境での実行、複数言語SDK、画像・動画関連機能も説明している。README記載の精度・速度は作者側のベンチマーク報告であり、独立検証は未確認。

## 目的・背景

- READMEは、候補メニューを事前に符号化し、入力に対して単一のエンコーダー・予測器の処理で選択肢の確率を得る方式を掲げる。作者は、自己回帰生成を使わずにルーティングすることで、生成待ち時間やJSON形式のずれを避ける設計だと説明している。

## 依存関係

- 提供されたREADME範囲では、実行に必要な依存パッケージやバージョンの記載を確認できない。

## 実行条件

- READMEはNano／Pro／Ultraのモデルサイズと、CUDA・MPS・CPU対応を示している。ただし、対応OS、必要なハードウェアの最低条件、具体的な実行環境は提供された範囲では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 提供されたREADME範囲では、インストールや推論を行う具体的なコマンド・手順を確認できない。

## 変更履歴

- 2026-12-29: 初回登録
