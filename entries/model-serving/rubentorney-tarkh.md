---
name: "Tarkh"
genre: "model-serving"
url: "https://github.com/RubenTorney/tarkh"
repo: "RubenTorney/tarkh"
license: "unknown"
stars: 104
language: "C++"
created: "2026-12-01"
updated: "2026-12-08"
forks: 12
open_issues: 1
commits_30d: 20
commit_cadence: "daily"
commits_90d: 20
size_kb: 10362
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるAtomic Chatの手順およびRTX 4060 Tiでの速度・比較・精度の主張と、対象リポジトリTarkhとの関連はREADMEで確認できない。これらの投稿者の主張は独立検証済みではない。ライセンスは不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-09"
first_seen: "2026-12-09"
sources: ["https://x.com/NFT_Chen/status/2130047996608081932"]
fetched_at: "2026-12-09T01:33:32.516221+00:00"
---

# Tarkh

## 出来ること

- READMEはTarkhを、Android向けのオフライン主体のモバイルLLMランタイム兼ワークスペースアプリとして説明し、Qwen4-35B-A3B、MiniCPM5-15B-A2.5B、Inkling-2-Miniの3種類のMoEアーキテクチャを挙げています。画像入力用mmprojの切替やローカルHTTP API機能にも触れています。README記載の速度・品質値は独立検証済みの実測として扱いません。

## 目的・背景

- READMEは、8〜16 GBのスマートフォンでモデルを端末内実行することを掲げ、クラウド呼び出しやAPIキーを使わない構成と説明しています。

## 依存関係

- READMEはquanta_coreを外部ランタイム依存のないC++20エンジンと説明しています。Androidアプリとエンジンの具体的なビルド依存関係はREADMEの確認範囲では不明です。

## 実行条件

- READMEはAndroid ARM64端末を対象として説明し、モデルごとの保存容量・アクティブRAMを記載しています。Galaxy S24 Ultra・12 GB RAMでの評価値も掲載されていますが、独立した実測として確認したものではありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 投稿にあるAtomic Chatの手順はTarkhの手順としてREADMEで確認できません。READMEはアプリガイドへのリンクを示していますが、そのガイド本文は確認資料に含まれていません。

## 変更履歴

- 2026-12-09: 初回登録
