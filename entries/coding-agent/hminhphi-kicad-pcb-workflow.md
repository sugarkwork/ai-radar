---
name: "kicad-pcb-workflow"
genre: "coding-agent"
url: "https://github.com/hminhphi/kicad-pcb-workflow"
repo: "hminhphi/kicad-pcb-workflow"
license: "MIT"
stars: 189
language: "JavaScript"
created: "2026-11-28"
updated: "2026-11-28"
forks: 13
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 1193
archived: false
flags: ["unverified"]
risk_notes: "4層基板では未検証です。電流チェック値は実測ではなく計算値です。READMEの事例は単一基板に基づくと記載されています。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Ryrenz/status/2136101849740505126"]
fetched_at: "2026-12-24T22:29:22.399282+00:00"
---

# kicad-pcb-workflow

## 出来ること

- KiCadでのPCB設計を、仕様からGerber出力までエージェントと進めるためのスキル群とスクリプトを提供します。回路図、配置、配線、ERC/DRC等の検証、電流チェック、製造用ファイル出力を扱います。READMEの事例では、2層基板の再配置・配線後にDRC 0 errors、unrouted 0を報告しています。

## 目的・背景

- 作者は実基板で得た手順と失敗例をまとめたと説明しています。例はESP32-S3 DevKit等を使った95 × 60 mmの2層ロボットコントローラ基板です。README記載の設計結果や電流値は作者による報告で、独立した実測とは確認されていません。

## 依存関係

- KiCadとそのPython（pcbnew）、Node.js 18以上、KiCadのPython環境にPyMuPDFとnumpyが必要です。KiCad MCP Serverも必要で、Freeroutingを使う場合はJavaが任意で必要です。

## 実行条件

- READMEではKiCad 10.0.8 / Windows 11でテストし、KiCad 9をMCP Serverの最小バージョンとしています。スクリプトはnpmパッケージ不要と記載されています。2層基板がテスト対象で、4層基板は未検証です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、`python install.py`で全エージェント向けにスキルを導入します。導入後、エージェントに対象基板と`pcb-design-workflow`スキルを指定して依頼します。個別の検証・出力スクリプトはREADMEの例にあるNode.jsまたはKiCad付属Pythonのコマンドで実行できます。

## 変更履歴

- 2026-12-24: 初回登録
