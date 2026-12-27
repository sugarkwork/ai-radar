---
name: "Anthropic formal-math"
genre: "other"
url: "https://github.com/anthropics/formal-math"
repo: "anthropics/formal-math"
license: "Apache-2.0"
stars: 2609
language: "Lean"
created: "2026-08-06"
updated: "2026-12-02"
forks: 310
open_issues: 49
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 11
size_kb: 32176
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿文はpermanentの主張が各域で成立すると要約しているが、READMEはpermanentについて標数2以外と限定している。 READMEはvp-vnpについて、Hamiltonian cycle polynomialと標数2以外のpermanentの回路下界を述べている。投稿文の「各域でpermanentにも成立」という要約とは一致しない。READMEはClaudeの論文とLean形式化を記載しているが、人間による査読・検証状況や主張の数学的妥当性は、このREADMEからは確認できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/NFT_Chen/status/2125098941482217839"]
fetched_at: "2026-12-27T21:58:36.025961+00:00"
---

# Anthropic formal-math

## 出来ること

- Lean 4による機械検査可能な形式化を公開している。vp-vnpプロジェクトは、Hamiltonian cycle polynomialおよび標数2以外のpermanentについて回路下界を扱い、READMEはVP ≠ VNPなどの帰結を掲げている。

## 目的・背景

- 各サブディレクトリは独立したLakeプロジェクトとして構成され、個別のLean toolchain pin、README、ビルド手順を持つ。vp-vnpにはClaude名義の論文が含まれる。

## 依存関係

- vp-vnpのREADME表記ではLean 4 v4.33.1とMathlib 0df444aを使用。

## 実行条件

- ビルドは対象プロジェクトのサブディレクトリ内で行う。リポジトリのCIは各プロジェクトの固定toolchainでlake buildとcomparator検査を実行する条件を説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対象のサブディレクトリへ移動し、そのフォルダのREADMEに記載されたビルド手順を実行する。リポジトリREADMEは各プロジェクト内でビルドするよう案内している。

## 変更履歴

- 2026-12-27: 初回登録
