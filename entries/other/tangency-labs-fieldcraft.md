---
name: "FieldCraft"
genre: "other"
url: "https://github.com/tangency-labs/fieldcraft"
repo: "tangency-labs/fieldcraft"
license: "Apache-2.0"
stars: 1094
language: "Rust"
created: "2026-10-13"
updated: "2026-12-25"
forks: 173
open_issues: 478
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 139630
archived: false
flags: ["unverified"]
risk_notes: "検証スイートの算例数・合格数や各種解析の精度はREADMEおよび投稿者の記述。独立した実行・再現確認はしていない。READMEに記載された各パッケージの詳細な実行条件・依存関係はこの資料から確認できない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Ryrenz/status/2123991043632689432"]
fetched_at: "2026-12-26T08:17:34.338573+00:00"
---

# FieldCraft

## 出来ること

- 公式READMEによると、SolidCraft由来のパラメトリック部品を含むCAD形式を開き、四面体・六面体メッシュや2Dメッシュを生成できる。線形静解析、固有振動数、非線形静解析、大変形・塑性、定常・過渡熱伝導と熱応力連成、陽解法動解析、格子ボルツマン法による流体解析を備えると説明されている。Abaqus、Nastran、LS-DYNA入力デッキの出力にも対応。デスクトップ、CLI、MCP経由のエージェント、ブラウザー版が案内されている。

## 目的・背景

- READMEは、CAD形状の変更後に別々のCAD・メッシュ・ソルバー間で作業をやり直す手間を避け、形状からメッシュ、解析設定、計算、結果表示までをFieldCraft内で扱う用途を掲げている。これはREADMEの説明であり、独立した比較評価ではない。

## 依存関係

- READMEはアプリケーションをpure Rustと説明し、MCP経由でAIエージェントを接続できるとしている。実行時依存関係の完全な一覧はREADME本文から確認できない。

## 実行条件

- README記載の配布先はmacOS（Apple silicon）、Windows x64、Linux（AppImage、tar.gz、deb、rpm、Flatpak）およびブラウザー版。CLIは各パッケージに同梱と記載。対応するブラウザーの種類や各OSの最小要件はREADME本文に記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、配布ページからOSに合うパッケージを取得し、部品を開いてメッシュを生成し、材料・拘束・荷重などを設定して解析し、結果を表示する。MCPを使う場合はREADMEからMCP文書へ進む。実際の操作結果は独立確認していない。

## 変更履歴

- 2026-12-26: 初回登録
