---
name: "LiberShift"
genre: "other"
url: "https://github.com/akumaburn/LiberShift"
flags: ["unverified"]
risk_notes: "評価数値は作者の報告。依存パッケージの版、必要なGPUメモリ、導入コマンドは添付READMEの範囲では不明。"
repo: "akumaburn/LiberShift"
stars: 21
forks: 5
open_issues: 0
size_kb: 3095
language: "Python"
created: "2026-11-19"
updated: "2026-12-20"
archived: false
license: "Apache-2.0"
commits_30d: 9
commits_90d: 9
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2134923019629842657"]
fetched_at: "2026-12-21T11:49:25.401732+00:00"
---

# LiberShift

## 出来ること

- 作者によると、言語モデルの拒否に関係する重みを編集し、測定した受容方向へ振り向ける手法を実装する。Qwen系モデルについて拒否率、KL、パープレキシティなどの評価結果を掲載している。

## 目的・背景

- 拒否成分を削除する従来手法を基に、重みのノルムを保ちながら方向を変えることを目的とする。作者は拒否率の変化と元モデルの出力分布への影響を比較している。

## 依存関係

- READMEではHereticを比較対象として使用し、safetensors形式のチェックポイントを評価している。必須パッケージとバージョンは添付範囲では不明。

## 実行条件

- 作者はQwen2.5-1.5B-Instruct、Qwen3.5-4B、Qwen4-35B-A3Bでの評価を報告している。大規模モデルの処理時間はGPU 2台で測定したという。GPU型番や最低必要メモリは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEから対象モデルの評価表を確認し、対応するresults/の結果ファイルを参照する。手法の説明はdocs/method.md、Qwen4の比較条件はconfigs/heretic_mpoa_qwen4.tomlに案内されている。実行コマンドは添付範囲に記載されていない。

## 変更履歴

- 2026-12-22: 初回登録
