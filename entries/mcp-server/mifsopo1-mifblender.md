---
name: "MifBlender"
genre: "mcp-server"
url: "https://github.com/mifsopo1/MifBlender"
repo: "mifsopo1/MifBlender"
license: "unknown"
stars: 157
language: "Python"
created: "2026-11-09"
updated: "2026-12-07"
forks: 16
open_issues: 3
commits_30d: 36
commit_cadence: "daily"
commits_90d: 36
size_kb: 57657
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIではライセンスがunknownです。READMEは無料・商用利用可と説明していますが、ライセンス条件を確認できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-08"
first_seen: "2026-12-08"
sources: ["https://x.com/CY160909/status/2130061539646292479"]
fetched_at: "2026-12-08T08:33:48.790028+00:00"
---

# MifBlender

## 出来ること

- READMEによると、MifBlenderは実行中のBlender内でAIアシスタントが作業するためのMCPサーバーとアドオンです。737個の型付き・検査付きツールを掲げ、ツール呼び出しの前に検査し、変更を読み戻して1段階のUndoとして扱うと説明しています。READMEはこれらの機能を説明していますが、独立した動作確認ではありません。

## 目的・背景

- READMEでは、AIアシスタントがBlender Pythonコードを毎回一から書く代わりに、Blender操作をツール経由で行う構成として紹介されています。

## 依存関係

- README記載のセットアップ手順ではuvを使用します。手動接続ではmifblender-mcpを利用します。macOSではPython 3.10以上が必要で、READMEはuvにPythonを用意させる方法を案内しています。GIF/WebPプレビューにはmacOSでffmpegを追加インストールするよう記載されています。

## 実行条件

- READMEはBlender 3.6～5.3を対象として掲示しています。Windowsはテスト済み、macOSはコントリビューターによるテストと説明されています。セットアップ時はBlenderを閉じ、セットアップ後にAIアプリを完全終了して再起動し、Blenderを開く手順です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- uvを用意してBlenderを閉じ、`uvx mifblender-mcp setup`を実行します。セットアップが示す計画を確認して進め、AIアプリを完全終了して再起動し、Blenderを開きます。READMEの例ではAIアプリに「Call bl_status, then add a rounded cube with a brushed metal material and render a preview.」と依頼します。手動導入の場合は、README記載のリリースZIPをBlenderのPreferences > Add-ons > Install from Diskから導入し、MifBridgeタブのListening表示を確認してからAIアプリを接続します。

## 変更履歴

- 2026-12-08: 初回登録
