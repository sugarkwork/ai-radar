---
name: "Tables"
genre: "mcp-server"
url: "https://github.com/taylorotwell/tables"
repo: "taylorotwell/tables"
license: "unknown"
stars: 370
language: "Rust"
created: "2026-12-22"
updated: "2026-12-24"
forks: 34
open_issues: 0
commits_30d: 42
commit_cadence: "daily"
commits_90d: 42
size_kb: 5262
archived: false
flags: ["unverified"]
risk_notes: "READMEにはライセンスの記載がなく、API取得値もunknownです。利用・再配布条件は確認できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/RoundtableSpace/status/2136178847712489490"]
fetched_at: "2026-12-24T20:34:21.898297+00:00"
---

# Tables

## 出来ること

- macOS向けのネイティブな表計算アプリです。READMEによると、SUM・IF・XLOOKUPなど100超の関数、通貨・パーセント・日付の表示形式、テキスト装飾、セル色、並べ替え、フィル、取り消し、CSVのインポート・エクスポートに対応します。内蔵MCPサーバー経由でエージェントが表を読み取り・作成・編集でき、エージェントの編集はCommand-Zで一段階ずつ取り消せます。エージェントは表を削除できないとREADMEにあります。

## 目的・背景

- READMEでは「ExcelのためのApple Notes」のような、最小限のネイティブ表計算アプリとして説明されています。表はMac上、Dropbox、iCloud Drive、または利用者が選ぶフォルダーに保存できます。

## 依存関係

- READMEはRust製でRuneを使用すると記載しています。追加の依存関係はREADMEに記載されていません。

## 実行条件

- Apple silicon搭載Macが必要です。READMEの導入手順は、リリースページからTables.zipを取得して展開し、Applicationsフォルダーへ移動するものです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. README記載のリリースURLからTables.zipを取得し、展開してApplicationsへ移動します。2. Claude Codeでは `claude mcp add --scope user tables -- /Applications/Tables.app/Contents/MacOS/Tables mcp`、Codexでは `codex mcp add tables -- /Applications/Tables.app/Contents/MacOS/Tables mcp` を実行して接続します。3. 例として「Make a table comparing these three quotes」のように依頼します。READMEによれば、アプリが閉じている場合は自動で開きます。

## 変更履歴

- 2026-12-24: 初回登録
