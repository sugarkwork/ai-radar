---
name: "Custom_OpenClash_Rules"
genre: "other"
url: "https://github.com/Aethersailor/Custom_OpenClash_Rules"
repo: "Aethersailor/Custom_OpenClash_Rules"
license: "CC-BY-SA-4.0"
stars: 6955
language: "Shell"
created: "2024-01-04"
updated: "2026-12-25"
forks: 1438
open_issues: 1
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 25418
archived: false
flags: ["unverified"]
risk_notes: "READMEは、中国本土でのアクセス・取得・利用を禁止すると記載。また、利用者は研究終了後24時間以内に素材を削除するよう求めている。DNS漏えい防止は設定だけで保証されず、README記載の条件下で実際にテストする必要がある。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/bkdgiffug/status/2123663128520958126"]
fetched_at: "2026-12-25T16:40:19.668644+00:00"
---

# Custom_OpenClash_Rules

## 出来ること

- OpenClash向けの設定・拡張リソースを提供する。READMEは、セットアップ文書、サブスクリプション変換テンプレート、YAML設定、ルールファイル、リモート上書きモジュール、補助スクリプトを列挙している。各リソースは個別に利用できると説明されている。

## 目的・背景

- OpenWrtとOpenClashの技術的な学習・研究向けに、メンテナーの実務経験をまとめた中立的な実装例・実験資料として公開されている。READMEは内容を非権威的なものとし、唯一または推奨の利用方法を示すものではないとしている。

## 依存関係

- READMEによると、各設定方法で必要なプラグインはOpenClashのみ。プロジェクトはプロキシサーバー、ノード、サブスクリプション、インターネット接続サービスを提供しない。

## 実行条件

- 具体的な設定ファイルごとの条件は各ディレクトリのREADMEを参照。DNS漏えい防止についてREADMEは、Wiki記載のFake-IP・トラフィック横取り・DNS設定が有効で、クライアントのDNS問い合わせと関連トラフィックがOpenClashを通る場合を条件として挙げ、実際の漏えいテストも必要としている。Wikiは中国語のみと記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startでは、初期設定や仕組みの学習はProject Wiki、変換テンプレート・YAML設定・リモート上書きはcfg/、既存設定へのルール追加・修正はrule/から始めるよう案内している。READMEは完全なセットアップにはWiki記載のOpenClash LuCI設定も適用するよう説明している。

## 変更履歴

- 2026-12-25: 初回登録
