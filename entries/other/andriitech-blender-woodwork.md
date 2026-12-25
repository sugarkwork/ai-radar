---
name: "Woodwork for Blender"
genre: "other"
url: "https://github.com/andriitech/blender-woodwork"
repo: "andriitech/blender-woodwork"
stars: 14
forks: 0
open_issues: 0
size_kb: 7604
language: "Python"
created: "2026-12-11"
updated: "2026-12-11"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2133321274386763889"]
fetched_at: "2026-12-25T12:03:05.329010+00:00"
---

# Woodwork for Blender

## 出来ること

- Blenderでキャビネットやキッチンを設計し、部材のカットリスト、切り出し図、A3ショップ図面、穴あけシート、費用見積もりを作成する。CSV・印刷用HTML・シートごとのDXFを書き出せる。README記載の機能で、実機での動作は独立確認していない。

## 目的・背景

- キャビネットの設計から、製作に使う部材一覧や図面の作成までをBlender内で扱うための拡張機能。

## 依存関係

- Blender拡張機能としての利用にはBlender 4.2以降が必要。キャビネットの計算部分は通常のPythonとしてBlender外でも実行できるとREADMEに記載。

## 実行条件

- READMEの手順では、配布リリースのZIPをBlenderの「Edit > Preferences > Get Extensions」から「Install from Disk…」でインストールし、3Dビューのサイドバーにある「Woodwork」タブから利用する。ファイル保存のため、拡張機能は書き込み権限を求める。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Blender 4.2以降に拡張機能のZIPをインストールする。 2. 3DビューでNキーを押し、「Woodwork」タブを開く。 3. 設定で板厚、前板、金具、接合方法などを指定し、「New cabinet」で形状や寸法を設定してキャビネットを追加する。 4. 「Cut list and drawings」で保存先を選び、「Cut list」「Drawings」を実行する。

## 変更履歴

- 2026-12-25: 初回登録
