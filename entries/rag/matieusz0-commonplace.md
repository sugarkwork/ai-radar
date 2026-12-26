---
name: "Commonplace"
genre: "rag"
url: "https://github.com/Matieusz0/Commonplace"
repo: "Matieusz0/Commonplace"
license: "Apache-2.0"
stars: 1
language: "Rust"
created: "2026-12-15"
updated: "2026-12-15"
forks: 1
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 100
size_kb: 41999
archived: false
flags: ["unverified"]
risk_notes: "READMEのAPK配布リンクは別オーナーの https://github.com/0xPD33/commonplace/releases/latest を指している。対象リポジトリとの関係や配布物の同一性は、添付READMEだけでは確認できない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/TheArthiAI/status/2133106390755643468"]
fetched_at: "2026-12-26T04:00:39.695866+00:00"
---

# Commonplace

## 出来ること

- Android端末内に保存したWikipediaなどの参照テキストを検索し、小型AIモデルで回答を作成して出典を示すオフライン研究アシスタント。READMEでは、比較、Wikidataの事実を使った計算、会話のフォローアップ、回答の出典照合も説明されている。これらの機能・性能説明はREADME上の作者の記述であり、独立検証済みではない。

## 目的・背景

- READMEによると、参照資料の分割と検索インデックス作成はデスクトップで一度行い、生成したパックを端末へ取り込んでオフライン検索に使う設計。アプリにAndroidのINTERNET権限を付けず、端末からネットワークを使えないようにする方針が説明されている。

## 依存関係

- README記載では、Pixel 10ではGemma 4 E2BをTensor G5 NPUで実行し、それ以外の端末ではLing-3.0-tinyまたはMiniCPM5-2Bをllama.cpp経由でCPU実行する。モデルの選択や端末条件により構成が異なる。

## 実行条件

- README記載の最低条件は、64-bit ARM CPU、Android 12以降、RAM 8 GB。Google Play Servicesは不要。初回のファイル取り込みには配布ファイル容量の約2倍の空き容量が必要とされる。作者はPixel 10とGrapheneOSでテストしたと記載しているが、記載された性能値は独立実測ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、最新APKと端末向けの参照資料・モデルファイルをダウンロードし、アプリのLibraryからDownloads内のファイルを選んで取り込む。取り込み時にSHA-256で検査すると説明されている。詳細なビルド手順はREADMEからリンクされたdocs/INSTALL.mdに案内されている。

## 変更履歴

- 2026-12-26: 初回登録
