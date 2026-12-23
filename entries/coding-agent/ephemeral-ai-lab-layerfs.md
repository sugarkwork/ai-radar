---
name: "LayerFS"
genre: "coding-agent"
url: "https://github.com/Ephemeral-AI-Lab/layerfs"
repo: "Ephemeral-AI-Lab/layerfs"
license: "MIT"
stars: 3407
language: "Rust"
created: "2026-08-10"
updated: "2026-12-23"
forks: 217
open_issues: 44
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 910806
archived: false
flags: ["unverified"]
risk_notes: "READMEによるとv2.0.0はsource-onlyで、リリースゲートはオーナーにより免除され未実行。v2.0.0は1.1.0のコード、homes、Storesと互換性がなく、電源喪失時の耐久性も未保証とされる。README記載のベンチマークはSQLite Storeで各行1サンプル、mainのc85cef5569における値。投稿の星数は投稿時点の記述で、確認済みメタデータでは3,407 stars。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/KOF97AI/status/2135715668653953046"]
fetched_at: "2026-12-23T15:08:19.507365+00:00"
---

# LayerFS

## 出来ること

- LayerFSは、共有されたコミット履歴の上に、各エージェント向けの完全な書き込み可能Workspaceを作るファイルシステム基盤。エージェントはそこで作業し、変更をコミットしてWorkspaceを終了する。READMEは複数Branchでの並行作業、競合時の拒否、再帰的なBranch作成、重複データを除くスナップショット保存などを機能として説明している。

## 目的・背景

- 複数のCoding Agentが同じリポジトリで作業する際の独立した作業領域と共有履歴を提供することを目的とする。容量・マウント速度・標準ツールの数値はREADME掲載のベンチマークであり、独立測定値ではない。READMEはSQLite Store、各行1サンプル、mainのc85cef5569での結果と記載している。

## 依存関係

- READMEにはSQLite Store（単一マシンの単一ファイル）とPostgreSQL（接続した全マシンで共有するデータベース）が記載されている。詳細な依存パッケージは添付READMEの確認範囲では不明。

## 実行条件

- README記載の対応環境はmacOS、Linux、Windows上のWSL2。WindowsはWSL2内でLinux hostとして動作し、ネイティブWindowsビルドはない。マシン種別はhost、dockerが3環境に対応し、apple-containerとlimaはmacOSのみ。READMEはv2.0.0をsource-onlyとし、リリースゲート未実行、1.1.0との非互換、電源喪失時の耐久性未保証を明記している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのプライベートrootでの例：`export LAYERFS_ROOT=/tmp/demo LAYERFS_CALLER="user_$USER"`、`mkdir -p /tmp/demo/src && echo "# api" > /tmp/demo/src/README.md`、`layerfs home init`、`layerfs store create shop`、`layerfs project init shop/api /tmp/demo/src`、`layerfs branch fork shop/api agent main`。続けて `echo "# Shop API" | layerfs file write shop/api agent /README.md -m "Update the title"` で編集し、`layerfs workspace mount shop/api agent --host`、`layerfs workspace exec host:agent 'echo hello > out.txt'`、`layerfs workspace commit host:agent -m "test output"`、`layerfs workspace unmount host:agent`、`layerfs branch publish shop/api agent` を実行する。これはREADME掲載手順であり、ここでは実行確認していない。

## 変更履歴

- 2026-12-23: 初回登録
