---
name: "Taper"
genre: "agent-framework"
url: "https://github.com/kaitoi-labs/taper"
repo: "kaitoi-labs/taper"
license: "GPL-3.0"
stars: 54
language: "Rust"
created: "2026-12-20"
updated: "2026-12-25"
forks: 4
open_issues: 0
commits_30d: 80
commit_cadence: "daily"
commits_90d: 80
size_kb: 9403
archived: false
flags: ["unverified"]
risk_notes: "写真や記述からのモデル作成、寸法変更、書き出しの説明は作者による記載です。実用性や再現性は独立に確認していません。Windowsのファイルプレビュー機能はREADMEでexperimentalとされています。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/CY160909/status/2136227699244892178"]
fetched_at: "2026-12-25T11:44:56.229063+00:00"
---

# Taper

## 出来ること

- READMEによると、説明文や参照写真から編集可能なパラメトリック3Dモデルを作り、寸法を調整してSTEP、GLB、STLへ書き出せます。ネイティブCLIはOBJにも対応すると記載されています。スクリプトで部品と寸法の関係を定義し、例ではノブの寸法変更に合わせて5個のノブとベゼルの寸法関係を保つ手順が示されています。

## 目的・背景

- 形状を一度生成して終わるのではなく、パラメータを変更して編集・再利用できるCADモデルをエージェントに扱わせるためのプロジェクトです。AIエージェントに写真からスクリプトを下書きさせる方法もREADMEで案内されています。これらは作者の説明であり、実用性や再現性は未確認です。

## 依存関係

- CLIとエージェントスキルの導入にはNode.js 20.11以降が必要です。READMEでは、モデリングと書き出しはPythonなしで動作すると説明されています。写真分析や追加チェック用ツールは任意で、Blenderは別途検出されます。

## 実行条件

- README掲載の基本導入はnpmでCLIをインストールし、続けて `taper skills install --global` を実行します。モデル作成後は `taper deliver <script> <出力先>` で書き出す例があります。任意のファイルプレビューはmacOS 13以降およびWindows x64/ARM64向けと記載され、Windows対応はexperimentalです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 空のフォルダで `npm install -g @kaitoi/taper` と `taper skills install --global` を実行し、エージェントセッションを再起動します。READMEの例では `taper example synth > synth.taper` でサンプルを作成し、`taper deliver synth.taper ./synth-output` で書き出します。生成された `view.glb`、`solid.step`、`print.stl` を確認できます。

## 変更履歴

- 2026-12-25: 初回登録
