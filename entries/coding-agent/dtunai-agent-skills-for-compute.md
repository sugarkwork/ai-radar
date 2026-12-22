---
name: "Agent Skills for Compute"
genre: "coding-agent"
url: "https://github.com/dtunai/agent-skills-for-compute"
flags: ["unverified"]
risk_notes: "unverified。実用性・再現性は未確認。READMEではClaude CodeとCursorの導入例を確認できる。Codex等の個別設定、OS要件、依存パッケージのバージョンは添付部分では不明。"
repo: "dtunai/agent-skills-for-compute"
stars: 9
forks: 0
open_issues: 0
size_kb: 451
language: "unknown"
created: "2026-02-07"
updated: "2026-03-11"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Rucyinthefire/status/2121545886555922456"]
fetched_at: "2026-12-21T07:35:12.766097+00:00"
---

# Agent Skills for Compute

## 出来ること

- AIコーディング支援向けの手順集。Materials ProjectではMPRester API、結晶構造、DFT物性、相図を扱うためのスキルを収録。RDKitでは分子入出力、記述子、フィンガープリント、部分構造検索、反応、3D配座を扱うスキルを収録する。ほかにRay、Dask、Slurm、Tritonなどの項目がある。

## 目的・背景

- 著者はLLMの学習・推論から科学計算までの作業を支援するため、AIコーディング支援ツール向けに構造化した指示を提供している。

## 依存関係

- READMEはMaterials ProjectのMPRester、RDKit、pymatgenなどを関連技術として挙げる。スキルごとの必須パッケージとバージョンは添付READMEでは確定できない。

## 実行条件

- READMEはClaude Code、Cursor、Codex、Gemini CLI、OpenCodeを対象として挙げる。手動導入ではリポジトリを複製し、アシスタントにskills/ディレクトリを指定する。OS要件と各サービスの認証条件は添付READMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のClaude Code向けコマンドは `claude install-skill agent-skills-for-compute`。Cursor向けにはリポジトリをリモートルールとして指定するか、`git clone https://github.com/dtunai/agent-skills-for-compute.git .cursor/skills/compute` で複製する。手順の実行確認は行っていない。

## 変更履歴

- 2026-12-22: 初回登録
