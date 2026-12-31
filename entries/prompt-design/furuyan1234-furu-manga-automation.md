---
name: "FURU Manga Automation / AI漫画制作の自動化"
genre: "prompt-design"
url: "https://github.com/FURUYAN1234/furu-manga-automation"
repo: "FURUYAN1234/furu-manga-automation"
license: "MIT"
stars: 0
language: "JavaScript"
created: "2026-12-31"
updated: "2026-12-31"
forks: 0
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 364
archived: false
flags: ["unverified"]
risk_notes: "デモが保護するのはローカルの一つの記録で、外部サービスへの送信完了や複数PC間の排他性は保証しない。READMEもネットワークドライブ等では保存先の排他的作成を別途検証するよう案内している。実機での独立検証は未確認。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/FURUYAN123456/status/2138480127935693184"]
fetched_at: "2026-12-31T07:22:54.419856+00:00"
---

# FURU Manga Automation / AI漫画制作の自動化

## 出来ること

- AI漫画制作向けの日本語・英語のプロンプトと制作フロー例を掲載。Node.jsデモでは同じ制作枠の記録を使って初回をCREATED、再実行をSKIPと判定する例を示す。JSON記録の破損・不一致・読み取り失敗時の扱い、複数プロセスでの競合例も説明している。

## 目的・背景

- 漫画制作の処理が途中で止まった後、同じ枠を再実行して作品を重複作成しないため、次の実行が再開判断に使える記録方法を共有する。READMEでは、デモはローカルの記録を扱い、外部サービスへの送信完了は保証しないと説明している。

## 依存関係

- READMEのクイックスタートでは追加パッケージ不要。

## 実行条件

- Node.js 22が使えるターミナルで、demo.mjsのあるフォルダーから実行する。APIキーは不要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHubのCode → Download ZIPから取得して展開し、demo.mjsのあるフォルダーで `node demo.mjs` を2回実行する。READMEの説明では初回がCREATED、2回目がSKIP。README記載のテスト例は `node --test demo.test.mjs`。

## 変更履歴

- 2026-12-31: 初回登録
