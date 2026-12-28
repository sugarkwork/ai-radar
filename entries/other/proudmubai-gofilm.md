---
name: "GoFilm"
genre: "other"
url: "https://github.com/ProudMuBai/GoFilm"
repo: "ProudMuBai/GoFilm"
license: "MIT"
stars: 2530
language: "Go"
created: "2023-04-04"
updated: "2026-04-23"
forks: 532
open_issues: 40
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 57205
archived: false
flags: ["unverified"]
risk_notes: "READMEでは管理画面の一部機能は開発中とされている。公開映画リソースの権利・利用条件、収集元の条件、および実際の稼働状況はREADMEから確認できない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/bkdgiffug/status/2130664513888207217"]
fetched_at: "2026-12-28T11:48:12.537293+00:00"
---

# GoFilm

## 出来ること

- Go製バックエンドとVue製フロントエンドによるオンライン視聴サイトを構築する。READMEによると、gocollyで公開映画リソースを収集し、robfig/cronで定期更新する。新バージョンでは管理画面から収集サイト、定期更新、サイト設定、画像同期、映画分類・情報を管理できると説明されている（管理機能の一部は開発中）。

## 目的・背景

- 作者は、自分用のアニメサイトを作りたいと思った経験をきっかけに、学習を続けながら映画サイトの各部分を実装・改善したとREADMEで説明している。

## 依存関係

- READMEが挙げる主な構成要素は、フロントエンドのVite、Vue、Element Plus、バックエンドのGin、GORM、go-redis、gocolly、robfig/cron。実際の依存バージョンや追加の稼働要件は、このREADME抜粋では確認できない。

## 実行条件

- READMEはDocker導入手順と1Panelでの導入案内を掲載し、フロントエンド・バックエンドのローカル起動方法は各ディレクトリのREADMEを参照するよう案内している。OS、必要なソフトウェアの版、最小資源要件はこのREADME抜粋では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEから `film/README.md` のDocker導入手順、または作者の1Panel導入案内へ進む。新バージョンのインストール方法と使用説明は `film` ディレクトリ内の説明ファイルを参照するよう記載されている。

## 変更履歴

- 2026-12-28: 初回登録
