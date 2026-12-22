---
name: "FigSmith"
genre: "other"
url: "https://github.com/jameshyojaelee/FigSmith"
repo: "jameshyojaelee/FigSmith"
license: "MIT"
stars: 29
language: "Python"
created: "2026-12-21"
updated: "2026-12-21"
forks: 5
open_issues: 1
commits_30d: 26
commit_cadence: "daily"
commits_90d: 26
size_kb: 439042
archived: false
flags: ["unverified"]
risk_notes: "公式README記載の機能・手順は実機で未検証であり、実用性と再現性は未確認。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2135259416496918829"]
fetched_at: "2026-12-22T08:42:35.257350+00:00"
---

# FigSmith

## 出来ること

- 公式READMEは、科学図版・生物学的模式図・科学アニメーションを作成するローカル中心のスタジオとして説明しています。Desktop、WASMブラウザー版、静的HPC CLIを案内し、図版監査、MCP連携、SVG・PDF・画像・動画などの出力機能を記載しています。これらはREADME上の説明で、個別機能の実動作は独立確認していません。

## 目的・背景

- READMEでは、学術誌向けの物理寸法プリセットや図版の投稿前チェックを備えた科学図版制作環境として紹介しています。

## 依存関係

- READMEのCLI手順は `npx @figsmith/cli` を利用します。READMEにはソースビルド時のRust/CargoとNode.js/npmの手順もあります。利用者側で必要となる全依存条件はREADME抜粋から確定できません。

## 実行条件

- READMEはDesktop、ブラウザー上のWASM版、Linux HPC CLIを案内しています。Desktopの配布対象としてmacOS、Windows、Linuxを列挙し、macOS未署名版は初回にプライバシーとセキュリティ設定で許可する方法を記載しています。個々の環境での動作は未確認です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のMCP設定例：`npx @figsmith/cli install-agent --host all --dry-run && npx @figsmith/cli install-agent --host all`。その後のヘッドレス監査例は `figsmith audit figure1.figsmith --json`、PDF出力例は `figsmith export figure1.figsmith --format pdf --out figure1.pdf` です。コマンド実行による確認はしていません。

## 変更履歴

- 2026-12-22: 初回登録
