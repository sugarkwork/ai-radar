---
name: "HalflingSwap"
genre: "other"
url: "https://github.com/YosAwed/HalflingSwap"
repo: "YosAwed/HalflingSwap"
license: "unknown"
stars: 1
language: "Swift"
created: "2026-12-15"
updated: "2026-12-16"
forks: 0
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 101
archived: false
flags: ["unverified"]
risk_notes: "Mac向け配布DMGはApple Silicon（arm64）向けで、Developer ID署名とApple公証はない。READMEではSwift実装とPython版の変換一致を3つのXDFで検証したと報告しているが、独立検証はしていない。リポジトリのライセンスはAPI情報で不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Awed_Urshy/status/2132634136091431285"]
fetched_at: "2026-12-26T11:53:57.473322+00:00"
---

# HalflingSwap

## 出来ること

- 標準2HD形式のXDF（1,261,568バイト）を、Halfling68k用の起動ディスクイメージへ変換する。ブートセクタを差し替え、HUMAN.SYSとCOMMAND.Xを除き、HALFLING.SYSを先頭クラスタから連続配置する。他のファイルとディレクトリは名前・属性・タイムスタンプを保って移行する。CONFIG.SYSにHalfling68kで動作しない項目があれば警告を出す。

## 目的・背景

- Human68kの起動ディスクをHalfling68kで起動できる形式に変換する。ファイルとして存在しない生セクタ依存データ（コピーガード等）は保持されない。アプリの動作はHalflingのDOSコール互換範囲に依存し、8.3を超えるファイル名は先頭8+3文字で判定される。

## 依存関係

- ソースからMacアプリをビルドする場合はXcode Command Line Toolsが必要。READMEに記載されたCLI手順はPython 3を使用する。

## 実行条件

- 配布DMGはApple Silicon（arm64）向け。署名とApple公証はない。CLIは `python3 halfling_swap.py INPUT.xdf [OUTPUT.xdf]`。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CLIでは `python3 halfling_swap.py INPUT.xdf [OUTPUT.xdf]` を実行する。MacアプリではXDFをウィンドウまたはアプリアイコンへドロップするか、「ファイルを開く…」から選択する。出力は入力と同じフォルダに `<名前>_halfling.xdf` として作成される。同名ファイルがあれば上書き確認がある。

## 変更履歴

- 2026-12-26: 初回登録
