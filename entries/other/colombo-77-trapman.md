---
name: "Trapman"
genre: "other"
url: "https://github.com/colombo-77/Trapman"
repo: "colombo-77/Trapman"
license: "Apache-2.0"
stars: 1547
language: "JavaScript"
created: "2026-12-28"
updated: "2027-01-01"
forks: 212
open_issues: 16
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 566
archived: false
flags: ["unverified"]
risk_notes: "侵入エージェントを長時間誘導する効果や負荷に関する記述はREADMEの作者による説明で、独立した実測としては確認していない。公開サーバーの運用にはCloudflareが必要とREADMEにあるが、ローカル実行には不要。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/yttySs/status/2138894491977429458"]
fetched_at: "2027-01-01T07:45:08.171499+00:00"
---

# Trapman

## 出来ること

- 侵入者向けに架空の企業ネットワークを模した、低対話型のハニーポットを提供する。複数のサービスやホストを応答させ、手がかりをたどると別のサービスへ進む構成。READMEによると、シェルや実システムはなく、外部への接続も行わない。

## 目的・背景

- 自動スキャンや攻撃エージェントを実環境から隔離された架空ネットワークへ誘導し、訪問者の時間を使わせながらリクエストを記録する用途。誘導効果に関する数値や性能の説明は作者の記述で、独立検証済みとは確認できない。

## 依存関係

- READMEでは外部依存なしとされ、実行にはNode.js 20以上が必要。公開サーバーへのデプロイではCloudflareが必要と記載されている。

## 実行条件

- ローカルではリポジトリをcloneして `npm start`。READMEには `npm run sim`、`npm test`、Docker Composeによる起動例もある。イベントは `data/events.jsonl` に記録され、`TRAP_CAPTURE=1` ではリクエストの完全記録を有効にする設定も説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone https://github.com/colombo-77/trapman.git && cd trapman`\n2. `npm start`\n3. 起動時に表示されるトークンを使い、READMEに記載されたローカルのダッシュボードへアクセスする。

## 変更履歴

- 2027-01-01: 初回登録
