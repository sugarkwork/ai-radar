---
name: "Apache Nutch"
genre: "other"
url: "https://github.com/apache/nutch"
repo: "apache/nutch"
license: "Apache-2.0"
stars: 3321
language: "Java"
created: "2009-05-21"
updated: "2026-12-30"
forks: 1287
open_issues: 8
commits_30d: 23
commit_cadence: "daily"
commits_90d: 51
size_kb: 139796
archived: false
flags: ["unverified"]
risk_notes: "投稿はApache NutchをWebクローラーとして紹介しているが、添付README本文ではクローラー機能の説明や一般利用向け手順を確認できない。READMEにあるのはIDE設定とInjector起動の説明。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/AKhomssi/status/2138349903965274372"]
fetched_at: "2026-12-31T19:01:59.671658+00:00"
---

# Apache Nutch

## 出来ること

- 公式READMEには、EclipseやIntelliJ IDEAでの開発環境設定と、Injectorを起動する手順が記載されている。投稿者はNutchをWebクローラーとして紹介しているが、その機能説明は添付README本文では確認できない。

## 目的・背景

- 投稿では、情報を収集・抽出・整理・接続して調査基盤を構築するためのGitHubプロジェクトの一つとして紹介されている。これは投稿者の説明であり、添付READMEで独立に確認した説明ではない。

## 依存関係

- READMEのIntelliJ IDEA設定ではJava 17以上を選択するよう記載。通常利用に必要な依存関係の全体は添付READMEから確認できない。

## 実行条件

- READMEのIDE手順では、実行前にnutch-site.xmlへhttp.agent.nameとplugin.foldersを設定し、plugin.foldersは通常<project_root>/build/pluginsを指す。Injectorの実行例ではcrawldbディレクトリとURLディレクトリを引数に指定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のIDE実行例：1) nutch-site.xmlにhttp.agent.nameとplugin.foldersを設定する。2) Java Application Configurationを作成し、メインクラスにorg.apache.nutch.crawl.Injectorを指定する。3) crawldbディレクトリとURLディレクトリを引数にして起動する。これはREADME上の手順で、実行結果は独立に確認していない。

## 変更履歴

- 2026-12-31: 初回登録
