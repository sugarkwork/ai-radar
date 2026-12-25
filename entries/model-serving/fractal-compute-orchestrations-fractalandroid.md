---
name: "FractalAndroid"
genre: "model-serving"
url: "https://github.com/Fractal-Compute-Orchestrations/FractalAndroid"
flags: ["unverified"]
risk_notes: "添付READMEには独自非商用ライセンスv3.1の表示があるが、LICENSE本文は未確認。性能改善率、プライバシー保護、帯域クレジットの交換条件は独立に確認できていない。 GitHub APIでライセンスを確認できていません。"
repo: "Fractal-Compute-Orchestrations/FractalAndroid"
stars: 4793
forks: 4
open_issues: 0
size_kb: 15959
language: "Kotlin"
created: "2025-11-21"
updated: "2026-11-13"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 2
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2123393356382556445"]
fetched_at: "2026-12-25T02:13:29.128224+00:00"
---

# FractalAndroid

## 出来ること

- READMEによると、Android端末でオンデバイスの連合学習や分割されたデータセットの学習を実行するクライアント。SoC温度、バッテリー、充電状態、RAM負荷を監視し、計算の実行を制御する設計。検証済みチェックポイントに応じて帯域クレジットを付与する仕組みも説明されている。

## 目的・背景

- スマートフォンで機械学習を動かす際の発熱、電池消費、メモリ圧迫を考慮し、端末の空きリソースを分散計算に利用することを目的とする。READMEはFractalCoreとの連携を説明している。

## 依存関係

- READMEにKotlin 1.9.0以上、TFLite、Firebase認証、Firestore、中央サーバーFractalCoreへの言及がある。各依存サービスの必須設定やバージョンは添付範囲では不明。

## 実行条件

- READMEのバッジはAndroid API 24以上を指定。SoC温度が40°Cを超える、バッテリーが80%を下回る、または従量制でないWi-Fiが切断されると計算を一時停止すると説明している。計算への参加は電源接続と従量制でないWi-Fi接続を前提としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの画面説明では、初期案内から端末認証を行い、登録情報を確認する。設定画面でテレメトリ閾値と充電方針を確認し、電源と従量制でないWi-Fiに接続して計算状態を確認する。ビルドコマンドは添付範囲に含まれていない。

## 変更履歴

- 2026-12-25: 初回登録
