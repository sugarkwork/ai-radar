---
name: "LEND"
genre: "model-serving"
url: "https://github.com/TUDa-HWAI/LEND"
repo: "TUDa-HWAI/LEND"
license: "unknown"
stars: 13
language: "unknown"
created: "2026-12-24"
updated: "2026-12-29"
forks: 1
open_issues: 1
commits_30d: 23
commit_cadence: "daily"
commits_90d: 23
size_kb: 2326
archived: false
flags: ["unverified"]
risk_notes: "READMEによるとコード、完全な評価一式、再現スクリプトは未公開で、サーバー停止を理由に公開が遅れる可能性がある。記載された性能値はREADME上の報告であり、独立実測ではない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/crazyMLguy/status/2138382098675425552"]
fetched_at: "2026-12-31T09:37:44.047906+00:00"
---

# LEND

## 出来ること

- READMEでは、LENDを使って小型drafterが直近128トークンを読み、target modelのKV cacheから遠方の情報を参照するspeculative decoding方式を説明している。Qwen3.5-4Bで構築したLendSparkについて、32K〜1Mトークンの入力での受理トークン数、KV cache使用量、SGLangでの速度を報告している。これらはREADMEに記載された評価結果で、独立実測ではない。

## 目的・背景

- 長い入力でdrafterが入力全体を再読する負荷に対し、targetが保持するKV cacheのattention head groupを借りて参照し、drafter側のKV cacheを小さく保つ方法を提示する研究リポジトリ。

## 依存関係

- READMEは学習・評価にDeepSpec、配信と速度測定にSGLangなどを利用したと記載している。実行に必要な依存関係やバージョンの一覧は、添付READMEでは確認できない。

## 実行条件

- コード、完全な評価一式、再現スクリプトはREADME記載時点で未公開。従って、このREADMEだけでは実行条件や再現手順を確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに実行手順は掲載されていない。コードと再現スクリプトの公開を待つ必要がある。

## 変更履歴

- 2026-12-31: 初回登録
