---
name: "pxl"
genre: "coding-agent"
url: "https://github.com/dunkbing/pxl"
repo: "dunkbing/pxl"
license: "unknown"
stars: 23
language: "Odin"
created: "2026-12-03"
updated: "2026-12-04"
forks: 0
open_issues: 1
commits_30d: 21
commit_cadence: "daily"
commits_90d: 21
size_kb: 239
archived: false
flags: ["unverified"]
risk_notes: "README記載の性能値・互換性・品質チェック効果は作者による説明で、独立検証は確認していない。ライセンスはGitHubの取得済みメタデータでunknown。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131109196611437011"]
fetched_at: "2026-12-27T23:46:00.530825+00:00"
---

# pxl

## 出来ること

- 描画スクリプトを実行してスプライトを編集可能な`.aseprite`ファイルとして保存する。結果はテキストグリッド、PNG、または全フレーム表示で確認できる。CLIとMCPサーバーを単一バイナリで提供し、GIFやPNGへの書き出しにも対応するとREADMEに記載。

## 目的・背景

- エージェントが複数ピクセルをまとめて描画し、結果を低コストで読み返して修正できるようにする目的で説明されている。エラー時は変更を適用せず、undoとスナップショット機能を備えるとの説明。これらの効果や比較値はREADMEにある作者の記述で、独立検証は未確認。

## 依存関係

- READMEでは、基本利用にAsepriteのインストールは不要と説明。エージェントからMCP stdioサーバーとして利用する場合はMCP対応クライアントを設定する。

## 実行条件

- README記載のインストール方法はmacOS/Linux向けシェルスクリプト、Windows向けPowerShell、またはReleasesのアーカイブ。CLIは`pxl`、MCPサーバーは`pxl mcp`で起動する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、バイナリをインストールし、MCPクライアントにコマンド`pxl`、引数`["mcp"]`を設定する。CLIなら`pxl eval <file.aseprite> [script|-]`でスクリプトを実行し、`pxl look <file.aseprite>`でテキストグリッドを確認する。

## 変更履歴

- 2026-12-27: 初回登録
