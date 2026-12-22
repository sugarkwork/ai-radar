---
name: "Arturia Efx Fragments の非公式リファレンス"
genre: "other"
url: "https://github.com/mergesun2005/arturia-efx-fragments"
repo: "mergesun2005/arturia-efx-fragments"
license: "unknown"
stars: 399
language: "Rust"
created: "2026-12-15"
updated: "2026-12-17"
forks: 0
open_issues: 0
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 7
size_kb: 670
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された製品機能、リリース履歴、互換性、移行手順の正確性や実用性は独立に確認できていない。READMEは非公式情報ページと明記しており、配布物の存在や動作も確認できていない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RoundtableSpace/status/2134421815418352049"]
fetched_at: "2026-12-21T16:18:05.669718+00:00"
---

# Arturia Efx Fragments の非公式リファレンス

## 出来ること

- READMEは、Arturia Efx Fragmentsについて、サンプルを粒状に加工する機能や複数のgrain cloud、変調、ホスト入力・サイドチェイン入力、プリセット保存などを説明している。これらはREADME上の説明で、独立に動作確認された機能ではない。

## 目的・背景

- READMEは、製品のリリース履歴や機能、バージョン3.4でのプリセット・ユーザーサンプル保存場所の変更をまとめた非公式の情報ページとしている。

## 依存関係

- READMEはWindows 10/11向けと記載している。プラグイン形式としてVST3、AAX、standaloneを挙げ、32-bit VST2はバージョン3.4.0で廃止したとしている。

## 実行条件

- READMEの記載では対象OSはWindows 10/11。実際の配布物、必要なホストや追加依存関係、各形式の動作条件は確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の移行手順: 1) 更新前に `ProgramData\Arturia\Efx Fragments` をzipにバックアップする。2) 3.4.2をインストールする。3) standaloneアプリを一度起動して新しいユーザーフォルダーを作成する。4) 旧 `.fragpreset` ファイルとサンプルフォルダーを `Documents\Arturia\Efx Fragments\User` にコピーする。5) preset browserで再スキャンする。手順と対象バージョンはREADMEの説明であり、実用性は未確認。

## 変更履歴

- 2026-12-22: 初回登録
