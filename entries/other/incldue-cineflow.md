---
name: "CineFlow"
genre: "other"
url: "https://github.com/incldue/CineFlow"
repo: "incldue/CineFlow"
license: "MIT"
stars: 612
language: "JavaScript"
created: "2026-07-06"
updated: "2026-12-05"
forks: 71
open_issues: 3
commits_30d: 71
commit_cadence: "daily"
commits_90d: 100
size_kb: 4864
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-07"
first_seen: "2026-12-07"
sources: ["https://x.com/fhwofjow51260/status/2120853451584225282"]
fetched_at: "2026-12-07T06:44:57.479050+00:00"
---

# CineFlow

## 出来ること

- READMEでは、TVBox設定やJSON配列などから片源を取り込み、設定済みの複数片源を横断して検索する機能を説明している。映画・番組の推薦や自然言語検索、アプリ内再生、再生履歴・続きからの再生、片源の手動測速、局域網機器への投屏なども記載されている。これらはREADMEに記載された機能であり、独立した実機検証結果ではない。

## 目的・背景

- デスクトップで映画・番組を発見し、設定した片源を検索して視聴するためのアプリとして説明されている。READMEは、片源をまたぐ検索結果をまとめ、アプリ内から再生を始められる点を特徴として挙げる。

## 依存関係

- READMEによると、映画・番組のメタデータ取得にTMDBを使用し、豆瓣APIを代替として使う。初回起動時にTMDB v3 API KeyまたはRead Access Tokenのどちらかを設定する手順が記載されている。

## 実行条件

- README記載の対応環境はWindows 10/11、macOS、Linux（AppImage）。Linux AppImageはx86_64向けで、実行前に実行権限を付与する手順が示されている。更新機能の説明では、macOSはApple Silicon向けarm64とIntel向けx64の配布物を区別している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、GitHub Releasesから対象OS向けの配布物を入手して起動し、設定画面でTMDB v3 API KeyまたはRead Access Tokenを入力して保存・接続テストを行う。片源は設定画面からTVBox設定、JSON配列、または「名称|接口地址」形式で取り込める。Linux AppImageは `chmod +x CineFlow-*-x86_64.AppImage` を実行してから起動する。

## 変更履歴

- 2026-12-07: 初回登録
