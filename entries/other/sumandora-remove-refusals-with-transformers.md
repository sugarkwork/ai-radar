---
name: "Removing refusals with HF Transformers"
genre: "other"
url: "https://github.com/Sumandora/remove-refusals-with-transformers"
flags: ["unverified"]
risk_notes: "READMEは粗い概念実証と説明しており、対応モデルには例外がある。RTX 2060 6GBでのテストはREADME記載の作者報告で、独立検証ではない。投稿者が主張する効果や「永久・無料」の条件は、このリポジトリのREADMEから確認できない。"
repo: "Sumandora/remove-refusals-with-transformers"
stars: 2499
forks: 375
open_issues: 1
size_kb: 232
language: "Python"
created: "2024-05-16"
updated: "2025-11-27"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/N01ennn/status/2125309113244499986"]
fetched_at: "2026-12-28T07:17:24.243961+00:00"
---

# Removing refusals with HF Transformers

## 出来ること

- Hugging Face Transformersを使って、LLMの拒否に関わる方向を除去する概念実証コード。READMEは、TransformerLensを使わない実装と説明している。

## 目的・背景

- LLMの拒否に関わる方向をモデルから取り除く手法を試すための実装。READMEは粗い概念実証と明記している。

## 依存関係

- Hugging Face Transformers対応モデルを対象とする。モデルのカスタム実装によっては動作せず、READMEは一部のQwen実装を例に挙げている。

## 実行条件

- READMEによるとRTX 2060 6GBでテストされ、主に3B未満のモデルが試されている。より大きなモデルでも動作したとの記載は作者報告で、独立した動作確認ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- compute_refusal_dir.pyとinference.pyでモデルと量子化設定を指定し、compute_refusal_dir.pyを実行してからinference.pyを実行する。READMEは用途に応じてcompute_refusal_dir.py内の設定変更が必要な場合があるとしている。

## 変更履歴

- 2026-12-28: 初回登録
