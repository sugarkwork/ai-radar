---
name: "Apex-Qwen4-35B-A3B"
genre: "model-serving"
url: "https://github.com/KarlMagenDavid/Apex-Qwen4-35B-A3B"
repo: "KarlMagenDavid/Apex-Qwen4-35B-A3B"
license: "unknown"
language: "Python"
created: "2026-12-16"
updated: "2026-12-16"
stars: 1
forks: 0
open_issues: 0
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 12
size_kb: 1525
archived: false
flags: ["unverified"]
risk_notes: "READMEは初期評価の手法上の問題を明示し、AIME/GPQAなどの初期差分を撤回・訂正しています。ここに示されたREADME本文は途中で切れているため、末尾の節やLICENSE本文は確認できていません。測定値・性能改善は配布者の報告で、独立検証は未確認です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/rS_alonewolf/status/2133325742935277987"]
fetched_at: "2026-12-25T14:12:09.485280+00:00"
---

# Apex-Qwen4-35B-A3B

## 出来ること

- READMEによると、Qwen4-35B-A3Bを基にしたBF16 post-trainingモデルと、MXFP8/NVFP4の.basalt、FP8、GGUF、MLX形式の重みを提供します。学習・評価・マージ・DFlash 2関連のスクリプトも収録すると説明されています。

## 目的・背景

- 作者は、VisionとRLのマージ、非同期vLLM RL、カスタムDFlash 2ドラフターの再調整を含むモデル開発・評価一式を公開すると説明しています。ベンチマーク値や最大776.9 tok/sはREADMEに記載された作者側の報告です。READMEは初期評価の方法上の問題と訂正内容も開示しています。

## 依存関係

- README本文で確認できた依存関係の記載はありません。

## 実行条件

- READMEにはRTX 5090 1枚でのMXFP8推論例が記載されています。個別スクリプトの依存関係や実行条件は、提示されたREADME本文だけでは確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README本文には、モデルの取得から推論までの具体的なセットアップ手順は確認できません。

## 変更履歴

- 2026-12-25: 初回登録
