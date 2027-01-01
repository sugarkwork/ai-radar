---
name: "FURU Terminal Tidy"
genre: "other"
url: "https://github.com/FURUYAN1234/furu-terminal-tidy"
repo: "FURUYAN1234/furu-terminal-tidy"
license: "unknown"
stars: 0
language: "C#"
created: "2026-12-29"
updated: "2026-12-29"
forks: 0
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 6128
archived: false
flags: ["unverified"]
risk_notes: "READMEの実験結果はWindows 11上の試験用コンソール4窓での1回分の観測で、成功率を示すものではありません。実行ファイルは未署名とREADMEに記載されています。利用条件は同梱のFURU Application Termsで確認してください。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/FURUYAN123456/status/2137754936855420972"]
fetched_at: "2027-01-01T05:52:21.929663+00:00"
---

# FURU Terminal Tidy

## 出来ること

- 補助処理と判断したコンソール窓を通知領域に収納し、バックグラウンドの処理には終了命令を送りません。トレイから個別または全窓を表示し直す、一時停止してすべて表示する、実行ファイルのパス単位で除外する操作が案内されています。対象は起動元や配置場所などの条件で判定され、ファイル名だけでは決まりません。

## 目的・背景

- 補助アプリを起動するたびに現れる黒いコンソール窓について、処理を継続させたまま通知領域に片づけるためのWindows用アプリです。

## 依存関係

- READMEでは実行条件として.NET Framework 4.8以降（4.x系列）を指定しています。ソースからビルドする場合は.NET Framework x64コンパイラを使用すると記載されています。

## 実行条件

- README記載の対象環境はWindows 11 x64、.NET Framework 4.8以降（4.x系列）です。ZIP全体を保管先フォルダーに展開してFuruTerminalTidy.exeを通常ユーザー権限で起動します。インストールやAPIキーは不要とされています。実行ファイルは未署名です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ZIP全体を保管先フォルダーに展開する。
2. FuruTerminalTidy.exeを通常ユーザー権限で起動する。
3. 時計付近の青いiにカーソルを合わせてアプリ名を確認し、トレイアイコンを右クリックする。
4. まず「すべて表示」を試し、必要に応じて「サインイン時に起動」を有効にする。

特定のプログラムを除外する場合は「常に表示」を選び、実行ファイルのフルパスを確認します。除外はパス単位なので、node.exeを除外すると同じ環境の別スクリプトも対象外になり得ます。未変更の展開物はPython 3.10以降でtools\\verify_package.pyを実行して同梱マニフェストとの差異を確認できますが、発行者の本人確認には使えないとREADMEに明記されています。

## 変更履歴

- 2027-01-01: 初回登録
