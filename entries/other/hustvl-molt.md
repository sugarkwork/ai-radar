---
name: "Mixture-of-Loops Transformer (MoLT)"
genre: "other"
url: "https://github.com/hustvl/MoLT"
repo: "hustvl/MoLT"
license: "unknown"
stars: 218
language: "Python"
created: "2026-11-25"
updated: "2026-12-22"
forks: 15
open_issues: 1
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 5
size_kb: 3852
archived: false
flags: ["unverified"]
risk_notes: "READMEでは大規模事前学習レシピ（700M/1.5B dense、3B MoE）とQwen3.5-0.8B-Base継続事前学習コードは未公開とされている。READMEの記述に基づく登録で、実機での動作や論文の性能値は独立検証していない。ライセンスは確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2126413251202220508"]
fetched_at: "2027-01-01T23:48:28.641316+00:00"
---

# Mixture-of-Loops Transformer (MoLT)

## 出来ること

- Transformerの層をループ間で再利用するMoLT系アーキテクチャの研究コードを公開。READMEによると、MoLT-R、MoLT-KV、MoL-Hybridのデコード実装と最適化推論カーネル、BlaGPT上の最小U-MoLT実装、MoLA Tritonカーネルと対応するユニットテストがある。

## 目的・背景

- ループ型Transformerの表現力と計算効率の両立を目指し、ループ間で何を受け渡すかを再検討する研究。READMEは、MoLAがKVをメモリとして深さ・ループ間で選択的に再利用すると説明している。

## 依存関係

- README本文から依存パッケージや必要なバージョンを確認できない。

## 実行条件

- README本文から必要なOS、ハードウェア、実行環境の条件を確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEからリンクされている実装ガイドを参照。初期実装はlanguage_tasks/BlaGPT/README_UMOLT.md、MoLT-R・MoLT-KV・MoL-Hybridのデコード実装はlanguage_tasks/BlaGPT/README_MOLT.md。

## 変更履歴

- 2027-01-02: 初回登録
