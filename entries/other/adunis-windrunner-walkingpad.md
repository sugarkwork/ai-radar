---
name: "Windrunner + WalkingPad Control"
genre: "other"
url: "https://github.com/adunis/windrunner-walkingpad-"
repo: "adunis/windrunner-walkingpad-"
license: "MIT"
stars: 0
language: "Lua"
created: "2026-11-06"
updated: "2026-11-18"
forks: 0
open_issues: 0
commits_30d: 20
commit_cadence: "daily"
commits_90d: 20
size_kb: 126010
archived: false
flags: ["unverified"]
risk_notes: "Bluetooth対応機種はREADMEに「A1、A1 Proおよびその他のWiLinkモデル」とある。WoW描画と実機でのベルト動作は未検証とREADMEに記載。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/RoundtableSpace/status/2119614702426951949"]
fetched_at: "2026-11-22T16:27:59.769975+00:00"
---

# Windrunner + WalkingPad Control

> 出典の確認日時: 2026-11-22 16:27 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- WindowsアプリはBluetooth経由でXiaomi / KingSmith WalkingPadを操作し、速度・時間・距離・歩数の確認、開始・停止・速度調整を行う。ゲーム連携には、ゲーム入力に合わせてベルトを動かす方式、ベルトの歩行速度に合わせてゲーム内キャラクターを動かす方式、トレッドミル単独の方式がある。WoWアドオンは手動でのセッション管理、歩行・走行距離とセッション履歴の記録、ゾーンマップ上のルート表示に対応する。機能説明はREADMEに基づく。

## 目的・背景

- ゲームをプレイしながら歩くことを目的とした、WalkingPad制御用WindowsアプリとWorld of Warcraft用歩行トラッカーの組み合わせ。アドオンとアプリの間はWoW画面内の白黒パターンをアプリが読み取り、アプリからはF11 / F12およびテンキー「/」の入力で状態を伝えるとREADMEに説明されている。

## 依存関係

- READMEに記載されたソース実行時の依存はPythonパッケージ `bleak`、`aiohttp`、`pywin32`。提示されたREADME末尾が `pip install bleak aiohttp pywe` で途切れているため、依存関係の全容は確認できない。配布物としてWindowsアプリとWoWアドオンのリリースを案内している。

## 実行条件

- アプリはWindows用。WalkingPadとのBluetooth接続時はKS Fit / Mi Homeアプリを終了するよう案内されている。WoWアドオンはRetail、Forever、Classicクライアントに対応するとREADMEに記載。WoWを管理者として実行している場合、キー入力を通すためアプリも管理者として実行する必要がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の最新リリースからWalkingPad.exeを起動し、WoWアドオンWindrunner.zipをWorld of Warcraftの `Interface\AddOns` に展開する（またはアプリのInstall Windrunnerを使う）。KS Fit / Mi Homeを終了してから接続する。アプリの実行ファイルは未署名のためWindows SmartScreenが警告する場合があるとREADMEに記載。

## 変更履歴

- 2026-12-05: 初回登録
