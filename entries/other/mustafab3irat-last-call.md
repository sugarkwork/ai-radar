---
name: "Last Call"
genre: "other"
url: "https://github.com/MustafaB3irat/last-call"
flags: ["unverified"]
risk_notes: "Jevキーを設定すると、タブのタイトル・整理済みURL・利用統計がTypeSafeに送信されるとREADMEは説明している。"
repo: "MustafaB3irat/last-call"
stars: 3
forks: 0
open_issues: 0
size_kb: 490
language: "JavaScript"
created: "2026-12-15"
updated: "2026-12-15"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/GitTrend0x/status/2133917926897897473"]
fetched_at: "2026-12-23T11:52:23.560140+00:00"
---

# Last Call

## 出来ること

- 開いているタブを整理候補に分類し、候補ごとに理由を表示する。重複タブの整理、リーディングリストへの移動、閉じたタブの復元に対応。現在のタブ、固定タブ、音声再生中のタブは整理候補から除外する。

## 目的・背景

- 増えすぎたタブの整理を支援するChrome拡張。最終閲覧時刻と訪問回数を利用し、メモリ情報とJevによる判断は任意で追加できる。

## 依存関係

- READMEでは依存パッケージなしと記載。Jevを利用する場合はTypeSafeのAPIキーが必要。キーなしではオフラインで動作すると説明されている。

## 実行条件

- Chrome 121以上。開発者モードで読み込む。ビルド工程は不要。OSの指定はREADMEに記載なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone https://github.com/MustafaB3irat/last-call.git` を実行。
2. `chrome://extensions` を開き、開発者モードを有効化。
3. 「パッケージ化されていない拡張機能を読み込む」で `last-call` フォルダーを選択。
4. ツールバーに固定。

## 変更履歴

- 2026-12-23: 初回登録
