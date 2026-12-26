---
name: "Hermes Proof Finder"
genre: "coding-agent"
url: "https://github.com/NousResearch/proof-finder"
repo: "NousResearch/proof-finder"
license: "MIT"
stars: 42
language: "Python"
created: "2026-12-02"
updated: "2026-12-23"
forks: 16
open_issues: 11
commits_30d: 32
commit_cadence: "daily"
commits_90d: 32
size_kb: 871
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2132324743885848884"]
fetched_at: "2026-12-26T21:57:20.569157+00:00"
---

# Hermes Proof Finder

## 出来ること

- Hermes Agent上でLean 4の定理証明探索、反例による反証、機械検証を行うプラグイン。READMEは、永続的なLean LSPとSQLite証明台帳、複数ラウンドのKanbanキャンペーン、Desktop UIを挙げている。検証手順として、`lake build`、`#print axioms`、隔離された`bwrap`環境での`lake comparator`を説明している。これらの機能・検証特性はREADMEの説明に基づき、独立した動作検証はしていない。

## 目的・背景

- Lean 4による形式的な証明と反例検証を、Hermes Agentのプラグインとして進めるためのリポジトリ。READMEでは、Phase 0で課題を作成・固定し、Phase Aで調査と相互モデル査読、Phase BでLean証明を並列実行し、検証後にPhase Cで論文を作成する流れを示している。

## 依存関係

- README記載の必須要件は、DesktopまたはGatewayを有効にしたHermes Agent、実行環境の`elan`（Lean 4と`lake`）、`ripgrep`。Linux/WSLで`math_python`のネットワークなしサンドボックスと`lake comparator`検証を使う場合は`bubblewrap`が必要。`math_python`には`python3`と`sympy`、`numpy`、`mpmath`、`z3-solver`が任意で必要。Phase Cの論文コンパイルには`tectonic`、`poppler-utils`（`pdfinfo`、`pdftoppm`）が任意で必要。

## 実行条件

- README記載の対応環境はLinuxのlocal実行、macOSのlocal実行、WindowsのWSL実行。WindowsではWSL経由でLean 4、`lake`、`bwrap`、`math_python`を利用し、WSLディストリビューションの既定値はUbuntu。導入後はプラグイン検証とHermes Gatewayの再起動が必要で、DesktopのProofs画面からMathlibを一度初期化してプロジェクトを開始する手順が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstartに従い、1) `hermes plugins install https://github.com/NousResearch/proof-finder`で導入するか、ローカルcheckoutをHermesのpluginsディレクトリへ配置して有効化、2) `hermes plugins validate "<hermes home>/plugins/proof-finder"`を実行してGatewayを再起動、3) Hermes DesktopのProofs（`/proofs`）で「Setup Mathlib」を実行、4)「Draft in chat」または既存の`Challenge.lean`を使う「New Project」から開始する。

## 変更履歴

- 2026-12-26: 初回登録
