---
name: "Fontsource"
genre: "other"
url: "https://github.com/fontsource/fontsource"
repo: "fontsource/fontsource"
flags: ["unverified"]
risk_notes: "個別フォントのライセンスは各パッケージで確認が必要。"
stars: 6345
forks: 202
open_issues: 36
size_kb: 194708
language: "TypeScript"
created: "2020-05-17"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/renproton/status/2120927764601848210"]
fetched_at: "2026-12-21T00:34:01.549856+00:00"
---

# Fontsource

## 出来ること

- オープンソースフォントを個別のNPMパッケージとして管理し、自サイトで配信できる。READMEはバージョン固定とオフライン読み込みを利点として挙げている。

## 目的・背景

- 外部フォント配信への依存を減らし、フォント更新を他のNPM依存関係と同様に管理する。READMEは追加のDNS・TCP接続を省くことで読み込み性能が改善し得ると説明している。改善幅は環境による。

## 依存関係

- フォントは個別のNPMパッケージとして配布される。追加フォントのCSS生成には汎用パッケージャーを使用するとREADMEに記載されている。

## 実行条件

- Webサイトで自前配信する構成を想定。個別フォントの利用条件は各パッケージのREADMEで確認する。具体的なランタイムの最低バージョンは添付READMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 利用するフォントを公式ディレクトリで探し、個別パッケージのREADMEでライセンスを確認する。対象のNPMパッケージを依存関係として管理し、サイトからフォントを配信する。詳細な導入構文は添付READMEに記載されていない。

## 変更履歴

- 2026-12-21: 初回登録
