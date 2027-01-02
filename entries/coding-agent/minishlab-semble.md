---
name: "Semble"
genre: "coding-agent"
url: "https://github.com/MinishLab/semble"
repo: "MinishLab/semble"
license: "MIT"
stars: 6615
language: "Python"
created: "2026-04-06"
updated: "2026-12-29"
forks: 305
open_issues: 6
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 31
size_kb: 10055
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/hsianghui/status/2139120918702285163"]
fetched_at: "2027-01-02T05:05:10.039493+00:00"
---

# Semble

## 出来ること

- エージェント向けのコード検索ライブラリ。自然言語の質問に対して関連するコード断片を返す。MCPサーバー、CLI、専用サブエージェントとして利用でき、ローカルのパスまたはGit URLを検索対象に指定できる。READMEはCPUで動作し、APIキー・GPU・外部サービスを必要としないと説明している。

## 目的・背景

- エージェントがリポジトリ全体をgrepしてファイルを読む代わりに、必要なコード断片を検索できるようにすることを目的としている。READMEではトークン削減率や速度・検索品質の数値も紹介されているが、ここでは作者によるベンチマーク主張として扱う。

## 依存関係

- READMEのクイックスタートではuvのインストール後にSembleをuv toolで導入する。実行時の追加依存関係やPythonの対応バージョンは、提示されたREADME本文から確認できない。

## 実行条件

- READMEによるとCPUで動作し、APIキー、GPU、外部サービスは不要。OSの対応範囲と必要なPythonバージョンは提示されたREADME本文に記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- uvを用意して `uv tool install semble` を実行し、続けて `semble install` を実行する。インストーラーで利用するエージェント連携方式を選ぶ。CLIで検索する場合は `semble search "authentication flow" ./my-project` のように質問とリポジトリパスを渡す。

## 変更履歴

- 2027-01-02: 初回登録
