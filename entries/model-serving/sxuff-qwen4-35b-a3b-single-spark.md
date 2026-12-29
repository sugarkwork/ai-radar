---
name: "Qwen4-35B-A3B Single-Spark Recipe"
genre: "model-serving"
url: "https://github.com/sxuff/qwen4-35b-a3b-single-spark"
flags: ["unverified"]
risk_notes: "リポジトリのライセンスは不明。添付READMEは途中で切れているため、セットアップの具体的な手順、ソフトウェアの版や導入条件の全体は確認できない。 GitHub APIでライセンスを確認できていません。"
repo: "sxuff/qwen4-35b-a3b-single-spark"
stars: 34
forks: 4
open_issues: 0
size_kb: 1300
language: "Python"
created: "2026-12-04"
updated: "2026-12-28"
archived: false
license: "unknown"
commits_30d: 5
commits_90d: 5
commit_cadence: "weekly"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/ai_hakase_/status/2137898462217740654"]
fetched_at: "2026-12-29T23:47:20.027625+00:00"
---

# Qwen4-35B-A3B Single-Spark Recipe

## 出来ること

- 単一のNVIDIA DGX SparkまたはASUS Ascent GX10上で、量子化されたQwen4-35B-A3BをHyperFlareと投機的デコードを使って提供するための構成。作者はv3.1構成で8並列のコード生成ストリームについて合計322.7 tok/sを報告しているが、結果は記載された構成と試験条件に依存する。

## 目的・背景

- GB10搭載機1台でのモデル提供を対象としたレシピ。READMEによると、標準のDSpine2は対象モデルの状態を読み取り、ドラフト用KVページを使わない設計になっている。

## 依存関係

- READMEに記載された構成はHyperFlare、量子化済みターゲットモデルlocal-inference-lab/Qwen4-35B-A3B-NVFP4、および標準のドラフターモデルtencent/Qwen4-35B-A3B-DSpine2-b8を使用する。

## 実行条件

- READMEの対象環境はNVIDIA DGX SparkまたはASUS Ascent GX10のGB10（SM121、128 GiBユニファイドメモリ）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの対象環境とモデル構成を確認し、リポジトリのセットアップ手順を参照する。添付されたREADMEの範囲には導入コマンドが含まれていないため、具体的な手順は確認できていない。

## 変更履歴

- 2026-12-29: 初回登録
