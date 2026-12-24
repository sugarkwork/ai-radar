---
name: "Google OR-Tools"
genre: "other"
url: "https://github.com/google/or-tools"
repo: "google/or-tools"
license: "Apache-2.0"
stars: 14747
language: "C++"
created: "2015-02-21"
updated: "2026-12-24"
forks: 2632
open_issues: 134
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 1321377
archived: false
flags: ["unverified"]
risk_notes: "投稿にある「生成した面の解なし判定」ワークフローは投稿者の説明であり、このリポジトリの公式資料でゲーム面の例や再現結果までは確認できていない。解の有無を調べる手法としての実用性・再現性は未確認。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Maxdkhye/status/2136077072611308021"]
fetched_at: "2026-12-24T19:45:24.877905+00:00"
---

# Google OR-Tools

## 出来ること

- 組合せ最適化のためのソフトウェア群。公式READMEはCP-SATを含む制約プログラミングソルバー、線形計画ソルバー、ナップサックや経路探索などのアルゴリズムを挙げている。投稿者は、ゲーム面の空間占有・障害物・クリア条件を数理制約にし、CP-SATで解のない面を検査する使い方を提案している。

## 目的・背景

- 投稿者の説明では、AIで多数のパズル面を作る際、各面に解があることを確かめる課題に制約求解を使う。提案手順は、AIで面のルールを生成し、制約に変換してCP-SATで解なしの面を除き、解のある案を人が調整するというもの。ゲーム面での動作例や効果は独立に確認されていない。

## 依存関係

- 公式READMEに記載されたビルド方式はBazelとCMake。投稿の手順を実行する際の具体的なパッケージ版や追加依存関係は、ここで提供された資料からは確認できない。

## 実行条件

- 公式READMEはUbuntu 18.04以降（64-bit）、macOS MojaveとXcode 9.x（64-bit）、WindowsとVisual Studio 2022（64-bit）でテストしたと記載。C++製で、Python、C#、Java向けラッパーを提供するとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 投稿者の提案手順：①AIで面のルールを複数生成する。②空間占有、障害物、通過条件を数理制約にする。③CP-SATで解のない面を判定する。④解のある案を残し、難易度や面白さを人が調整する。制約の具体的な符号化や実行コマンドは投稿に示されていない。

## 変更履歴

- 2026-12-24: 初回登録
