---
name: "X-Battery"
genre: "other"
url: "https://github.com/youmikk/X-Battery"
flags: ["unverified"]
risk_notes: "作者によると対応は一部の型番・接続方式に限られ、新規プロトコルの一部は全型番の実機検証が未完了。更新確認や任意のフィードバック送信には通信を伴う。"
repo: "youmikk/X-Battery"
stars: 108
forks: 14
open_issues: 30
size_kb: 11497
language: "Rust"
created: "2026-10-21"
updated: "2026-12-23"
archived: false
license: "GPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/fhwofjow51260/status/2133546996900487448"]
fetched_at: "2026-12-25T03:10:29.184533+00:00"
---

# X-Battery

## 出来ること

- 対応するマウス、キーボード、ヘッドセット、ゲームパッドの電量をタスクバーやトレイに表示する。機器によってDPI、ポーリングレート、音量なども調整できる。

## 目的・背景

- 作者は複数ブランドの外設電量を一元表示し、日常の読み取りと設定をローカルで行う用途を説明している。

## 依存関係

- ソースからのビルドには Rust GNU ツールチェーンと MinGW-w64 GCC が必要。READMEでは GCC を PATH に追加するよう指定している。

## 実行条件

- Windows 10 1809（17763）以降の x64。Windows 動的光効果には対応する Windows 11 と互換ハードウェアが必要。ポータブル版は単一ファイルで管理者権限不要と作者が説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHub Releases のポータブル版または Microsoft Store 版を取得する。対応する接続方式で機器を接続して起動し、タスクバー電量バーまたはトレイアイコンをクリックする。認識されない場合は接続方式を確認し、機器を起こして再刷新する。

## 変更履歴

- 2026-12-25: 初回登録
