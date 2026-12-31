---
name: "修狗TV（xiugou-tv）"
genre: "other"
url: "https://github.com/qfw66/xiugou-tv"
repo: "qfw66/xiugou-tv"
license: "GPL-3.0"
stars: 782
language: "Dart"
created: "2026-10-18"
updated: "2026-12-21"
forks: 95
open_issues: 16
commits_30d: 13
commit_cadence: "weekly"
commits_90d: 35
size_kb: 103599
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/bkdgiffug/status/2138276168105378280"]
fetched_at: "2026-12-31T06:52:34.024071+00:00"
---

# 修狗TV（xiugou-tv）

## 出来ること

- Windows向けのデスクトップ映像再生クライアント。点播とテレビライブの視聴、分類・検索・選集、EPG、TVBoxの影视配置JSON・多仓リスト・CMSリストの取り込み、互換Spiderプラグインの実行に対応するとREADMEに記載。libmpvベースでD3D11VA・DXVA2のハードウェアデコード、0.5～3.0倍速、音声・映像・字幕トラックの切替、再生位置の保存、手動または自動の线路切替、弾幕機能を説明している。ソフト自体は映像ソースを提供せず、利用者が設定を追加する方式。

## 目的・背景

- 既存の影视設定や互換Spiderプラグインを取り込み、点播とライブを同じ画面で利用できるようにするWindows向けクライアント。READMEでは、既存の站点設定を概ねそのまま再利用できると説明している。

## 依存関係

- READMEによると再生はmedia_kit経由のlibmpvを使用。Windows配布パッケージにはJava、Node、Python、PHPおよびメディア実行環境が含まれる。ソースからのビルドでは弾幕と共有スキップ区間に保守者運用のオンラインサービスが関係するが、弾幕は自分のサービスURLを設定でき、未設定ならリクエストを送らないと記載。

## 実行条件

- README記載の対象はWindows 10/11 x64。GitHub Releasesからインストーラー版またはポータブル版を入手でき、ポータブル版は書き込み可能なディレクトリへ展開して実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHub ReleasesからWindows版を入手する。ポータブル版は書き込み可能なディレクトリに展開して `xiugou_tv.exe` を起動。設定画面から手元の影视配置やライブチャンネル表を読み込む。READMEでは、ソフト自体にコンテンツソースは含まれず、利用者が追加した設定の内容を再生するとしている。

## 変更履歴

- 2026-12-31: 初回登録
