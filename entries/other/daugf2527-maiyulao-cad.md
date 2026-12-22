---
name: "Maiyulao CAD（卖鱼佬看图王）"
genre: "other"
url: "https://github.com/daugf2527/maiyulao-cad"
flags: ["unverified"]
risk_notes: "READMEでは複雑な天正オブジェクトの一部は未対応。著者による検証では、安定した面積参照値がある364件のうち18件が許容誤差を超えた。施工・調達に使う数量は単位と縮尺を確認し、独立に照合する必要がある。"
repo: "daugf2527/maiyulao-cad"
stars: 658
forks: 95
open_issues: 36
size_kb: 18576
language: "Rust"
created: "2026-12-09"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Chenfacai0/status/2134866953391018141"]
fetched_at: "2026-12-21T13:43:31.644369+00:00"
---

# Maiyulao CAD（卖鱼佬看图王）

## 出来ること

- 著者によると、DWG/DXFの読み取り、ブロック数・線長・正味面積の集計、CSV/JSON出力、寸法偽装チェック、改訂図面の差分表示、検索可能なベクターPDFへの変換が可能。AIによる作図・編集は新規ファイルに書き出す。天正図面の複雑な要素は一部解析できず、警告が出る。

## 目的・背景

- AutoCADや天正を導入せずにCAD図面を読み取り、数量拾い、図面レビュー、作図をAIツールやCLIから行うためのプロジェクト。READMEは図面処理をローカルで行うと説明している。

## 依存関係

- READMEはAutoCADとODAを不要としている。CLIまたはMCP経由で利用でき、Python、Node.js、Docker向けの利用方法も案内されている。詳細な依存パッケージと最低バージョンは添付READMEでは不明。

## 実行条件

- READMEではWindows、macOS、Linux、Android（Termux）を対象としている。MCP設定はコマンド `maiyulao-cad`、引数 `mcp`。MITライセンス。数量利用前に図面単位・縮尺と警告を確認する。高密度図面の面積計算には数十秒かかる場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Releasesから対象環境のパッケージを取得する。CLIで `maiyulao-cad --help` を確認する。MCPを使う場合はAIツールにコマンド `maiyulao-cad`、引数 `mcp` を設定する。図面を指定し、例えば扉・窓の個数、レイヤー別の壁長、正味面積を集計してCSVに出力するよう依頼する。

## 変更履歴

- 2026-12-22: 初回登録
