---
name: "Riemann-8K"
genre: "eval"
url: "https://github.com/waltonfuture/Riemann-8K"
flags: ["unverified"]
risk_notes: "READMEではQwen3.8-27Bの結果を確認できるが、投稿にある「3モデルで平均pass@1が倍増」「改善の75%以上が新規問題による」という主張は確認できない。リポジトリのライセンスはREADMEに記載がなく、APIメタデータでも不明。 GitHub APIでライセンスを確認できていません。"
repo: "waltonfuture/Riemann-8K"
stars: 12
forks: 2
open_issues: 0
size_kb: 7
language: "unknown"
created: "2026-12-15"
updated: "2026-12-22"
archived: false
license: "unknown"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/NFT_Chen/status/2135852531658129689"]
fetched_at: "2026-12-24T10:28:53.966574+00:00"
---

# Riemann-8K

## 出来ること

- Riemann-8Kは、リーマン予想のLean形式化に含まれる中間定理から作成した、8,058件の証明デモを収録するデータセットです。READMEによると、4,782問の演習が4,139個の中間定理に由来し、各デモには教師モデルの推論とLeanで検査した形式的解答が含まれます。学習データとQwen3.8-27Bのファインチューニング済みモデルへのリンクも掲載されています。

## 目的・背景

- 形式的証明の途中状態などから複数形式の演習を作り、形式検証済みの解答を学習データとして集める方法を示しています。README掲載のベンチマーク表では、Qwen3.8-27Bの平均pass@4が22.45%から46.38%に変化したと報告されています。これはREADMEに記載された著者側の評価結果であり、独立した再測定ではありません。

## 依存関係

- READMEの検証手順ではLeanを使って完全な証明を検査します。学習・推論環境の依存パッケージやバージョンはREADMEに記載されていません。

## 実行条件

- READMEはデータセットと学習済みモデルをHugging Faceで公開したと案内しています。利用に必要な環境、ハードウェア、ライセンス条件はREADMEから確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順概要は、(1) 元の証明を再生して演習の文脈を復元し、モデルが補う部分を隠す、(2) 複数の教師モデルに同じプロンプトを与えて解答を生成する、(3) 証明全体を再構成してLeanで検査する、(4) 重複を除き、異なる検証済み解答を残す、です。READMEには許容する公理依存の扱いも記載されています。

## 変更履歴

- 2026-12-24: 初回登録
