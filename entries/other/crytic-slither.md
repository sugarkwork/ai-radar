---
name: "Slither"
genre: "other"
url: "https://github.com/crytic/slither"
repo: "crytic/slither"
license: "AGPL-3.0"
stars: 6427
language: "Python"
created: "2018-09-05"
updated: "2026-12-11"
forks: 1189
open_issues: 532
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 12
size_kb: 75781
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/RoundtableSpace/status/2121728631752028298"]
fetched_at: "2026-12-16T15:27:15.043411+00:00"
---

# Slither

## 出来ること

- Solidity・Vyperの静的解析フレームワーク。脆弱性検出器、コントラクト情報の表示、Pythonでカスタム解析を作成するAPIを備える。READMEは、検出結果の誤検知が少ないことや脆弱性発見への有用性も説明しているが、個別の検出結果や効果は対象コード・条件による。

## 目的・背景

- 開発者がコントラクトの脆弱性を見つけ、コード理解を深め、カスタム解析を試作するためのツールとして紹介されている。

## 依存関係

- Python 3.10以上が必要。対応するコンパイルフレームワークを使わない場合はSolidityコンパイラsolcが必要で、READMEはsolc-selectを推奨している。

## 実行条件

- Hardhat、Foundry、Dapp、Brownieのプロジェクトでは、プロジェクトディレクトリで `slither .` を実行する。依存関係があるプロジェクトでは、基盤となるコンパイルフレームワークを使ってソースをコンパイルするため、この方法が推奨されている。依存関係をimportしない単一ファイルは `slither tests/uninitialized.sol` のように指定できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のuvを使う方法では、`uv tool install slither-analyzer` でインストールし、対象プロジェクトで `slither .` を実行する。インストールせず実行する場合は `uvx --from slither-analyzer slither <target>` を使う。READMEのコマンド例であり、この環境での実行・再現は確認していない。

## 変更履歴

- 2026-12-16: 初回登録
