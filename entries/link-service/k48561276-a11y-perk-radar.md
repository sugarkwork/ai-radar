---
name: "Perk Radar"
genre: "link-service"
url: "https://github.com/k48561276-a11y/Perk-Radar"
repo: "k48561276-a11y/Perk-Radar"
license: "GPL-2.0"
stars: 17
language: "JavaScript"
created: "2026-12-18"
updated: "2026-12-22"
forks: 5
open_issues: 4
commits_30d: 64
commit_cadence: "daily"
commits_90d: 64
size_kb: 13070
archived: false
flags: ["unverified"]
risk_notes: "投稿では v1.2.0、約24 Star とされているが、取得済み情報では現在の Star 数は17。READMEは無料モデルの個人資格・在庫・全活動ページを自動確認しないと明記しており、対象条件や提供状況は各公式ページで確認が必要。無料試用の自動更新やAPIの入力・出力保持にも注意。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/KOF97AI/status/2135364017703305415"]
fetched_at: "2026-12-23T01:30:41.912122+00:00"
---

# Perk Radar

## 出来ること

- 無料API枠、学生向け割引、開発者特典、無料モデルの入口を一覧し、申請条件・期限・公式根拠を確認できる。地域での絞り込み、検索、保存、共有に対応する。ローカルサービスは情報源をスキャンし、期限前の通知を設定可能。通知先は標準でターミナル、追加設定でメール、Webhook、企業微信に対応する。公開ページとオフライン版はスナップショットで、定期スキャンにはローカルサービスの稼働が必要。

## 目的・背景

- 無料AI枠や学生・開発者向け特典の申請条件、締切、自動更新の有無を確認しやすくする集約看板。READMEでは、掲載情報が全ての提供元や活動を網羅する保証はなく、個人資格や在庫を自動確認しないと説明している。

## 依存関係

- READMEのクイックスタートでは Node.js 22.13 以上（Node.js 24を推奨）を案内し、依存関係を `npm ci` でインストールする。

## 実行条件

- ローカル監視はプロセスを動かし続ける必要があり、PCのスリープ、ネットワーク切断、プロセス終了中は停止する。複数インスタンスで同じ状態ディレクトリを共有する運用は非対応。

対応言語: ブラウザーUIは簡体字中国語、繁体字中国語、英語、日本語、韓国語、フランス語、スペイン語、ドイツ語。福利の詳細条件は中英併記。（出典: https://github.com/k48561276-a11y/Perk-Radar）
日本語対応: ブラウザーUIに日本語が含まれる。福利の詳細条件は中英併記とされ、日本語での詳細条件提供はREADMEから確認できない。（出典: https://github.com/k48561276-a11y/Perk-Radar）

## 最短手順

- README記載の手順：`git clone https://github.com/k48561276-a11y/Perk-Radar.git`、`cd Perk-Radar`、`npm ci`、`npm start`。その後ローカル看板をブラウザーで開く。初回の各フィード取得は履歴全体を通知せず、基準状態として記録する。

## 変更履歴

- 2026-12-23: 初回登録
