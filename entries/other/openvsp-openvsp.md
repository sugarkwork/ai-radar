---
name: "OpenVSP"
genre: "other"
url: "https://github.com/OpenVSP/OpenVSP"
repo: "OpenVSP/OpenVSP"
license: "unknown"
stars: 928
language: "C"
created: "2012-01-14"
updated: "2027-01-01"
forks: 384
open_issues: 26
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 644212
archived: false
flags: ["unverified"]
risk_notes: "READMEでNOSA 1.3ライセンスと明記されているが、添付READMEの後半とLICENSE本文は確認できていないため、具体的な利用条件は未確認。提示されたREADMEは途中で終わっており、実行条件の全容も確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2137882826016240091"]
fetched_at: "2027-01-01T11:55:31.818151+00:00"
---

# OpenVSP

## 出来ること

- 航空機の3Dモデルを一般的な工学パラメータで作成し、工学解析に適した形式へ処理できる。

## 目的・背景

- READMEによると、前身プロジェクトは1990年代初頭からNASA向けに開発され、2012年1月にNOSA 1.3のもとでオープンソース公開された。

## 依存関係

- 利用者は通常、依存ライブラリの詳細を意識する必要はないとREADMEにある。ビルドまたはVSP API利用時は依存関係の確認が必要。ビルド関連の記載として、C++17対応コンパイラとCMake 3.24が挙げられている。Python APIモジュールをビルドする場合はPythonとNumPyが必要で、SWIGは任意依存として記載されている。

## 実行条件

- READMEでは、GUI、API、ユーザー操作なしのバッチ実行に対応すると説明している。提示されたREADMEの範囲では、利用者向けのOS別実行条件や配布バイナリ要件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの提示範囲には、インストールや操作の具体的手順は確認できない。

## 変更履歴

- 2027-01-01: 初回登録
