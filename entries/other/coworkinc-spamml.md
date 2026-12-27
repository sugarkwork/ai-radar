---
name: "spamml"
genre: "other"
url: "https://github.com/coworkinc/spamml"
repo: "coworkinc/spamml"
license: "MIT"
stars: 101
language: "JavaScript"
created: "2026-12-25"
updated: "2026-12-25"
forks: 5
open_issues: 0
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 9
size_kb: 1420
archived: false
flags: ["unverified"]
risk_notes: "評価値はREADME記載のテスト条件に限られる。READMEは学習データの偏り、最近のフィッシングのカバー不足、AI生成メールでの正常メール誤判定などを説明しており、実メール環境での性能は未確認。判定結果だけでメールを拒否・削除しないようREADMEが案内している。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/KOF97AI/status/2136840529782673422"]
fetched_at: "2026-12-27T04:33:21.125727+00:00"
---

# spamml

## 出来ること

- メールの件名、テキスト本文、HTML本文、From、Reply-To、添付ファイル名と種類を入力し、不要メールである確率、閾値による判定、種類、理由を返す。READMEではNode 20以降、Cloudflare Workers、ブラウザーで利用できると説明されている。SPF、DKIM、DMARC、ブロックリストは確認しないため、既存のメール認証やフィルターと併用する。

## 目的・背景

- READMEは、メール向けの小さな迷惑メール・フィッシング判定モデルとして説明している。モデル単体の補助信号として利用し、スコアだけでメールを拒否または削除しないよう案内している。

## 依存関係

- READMEによると依存パッケージはなく、ネットワーク通信もしない。

## 実行条件

- README記載の対応環境はNode 20以降、Cloudflare Workers、ブラウザー。各環境の追加設定や細かな制約はREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、`npm install github:coworkinc/spamml#v0.3.0` で導入し、`import { score, threshold } from "spamml"` として `score({...})` にメール情報を渡す。各入力項目は任意。DMARCが通らなかった場合は、メールサーバー側で判定した結果を `senderVerified: false` として渡す。信頼済み送信者の扱いはバージョン0.3.0で変更されており、Fromアドレスは偽装可能とREADMEが注意している。

## 変更履歴

- 2026-12-27: 初回登録
