---
name: "Pi-SearXNG"
genre: "rag"
url: "https://github.com/PeasKeeper/Pi-SearXNG"
flags: ["unverified"]
risk_notes: "ライセンスは取得済み情報では不明。READMEによるとページ取得時のDNS解決後のIPは検査せず、プライベートネットワークへのアクセスは既定で許可される。不要なら allowPrivateNetwork を false に設定する。 GitHub APIでライセンスを確認できていません。"
repo: "PeasKeeper/Pi-SearXNG"
stars: 2
forks: 0
open_issues: 0
size_kb: 70
language: "TypeScript"
created: "2026-12-16"
updated: "2026-12-16"
archived: false
license: "unknown"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/GitTrend0x/status/2133457292523721176"]
fetched_at: "2026-12-25T06:41:58.192928+00:00"
---

# Pi-SearXNG

## 出来ること

- Pi の現行モデルを使う web_research が、SearXNG 検索と HTML ページの読取を独立した一時コンテキストで行い、出典リンク付きの回答を主セッションに返す。/research で手動実行でき、steps は 1～10、既定値は 6。

## 目的・背景

- 検索結果やページ本文を主セッションから分離して調査するための Pi 拡張。README では別 MCP サーバーを必要としない構成を説明している。

## 依存関係

- Pi coding agent と JSON API を有効にした SearXNG を使用する。HTML 抽出には @mozilla/readability、linkedom、turndown を利用できる。手動配置時は内蔵 HTML→Markdown パーサーも利用可能と README に記載されている。

## 実行条件

- SearXNG の最終 URL を設定する。認証が必要なら headers を指定する。設定は ~/.pi/agent/pi-searxng.json に作成され、SEARXNG_URL も利用できる。任意の KV キャッシュ保存機能は既定で無効。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. pi install git:github.com/peaskeeper/pi-searxng を実行する。
2. SearXNG の settings.yml の search.formats に json を追加する。
3. pi を起動し、生成された設定ファイルの searxngUrl にサーバーの URL を設定する。
4. /research --steps=3 調査内容 で実行する。

## 変更履歴

- 2026-12-25: 初回登録
