---
name: "RH-H3-Infinite"
genre: "video-gen"
url: "https://github.com/RH-RunningHub/RH-H3-Infinite"
repo: "RH-RunningHub/RH-H3-Infinite"
license: "Apache-2.0"
stars: 27
language: "Python"
created: "2026-12-15"
updated: "2026-12-22"
forks: 1
open_issues: 0
commits_30d: 13
commit_cadence: "weekly"
commits_90d: 13
size_kb: 7447
archived: false
flags: ["unverified"]
risk_notes: "READMEの性能値や比較結果は作者による報告で、独立した実測として確認したものではありません。README内のベンチマーク条件や主張の全項目は独立検証していません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ren_ai_coach/status/2136791017894314314"]
fetched_at: "2026-12-26T14:45:19.685386+00:00"
---

# RH-H3-Infinite

## 出来ること

- READMEは、MiniMax-H3向けの音声・動画生成基盤として、複数GPUでのリアルタイムストリーミング、単一GPUでの長尺オフライン生成、複数画像・動画・音声参照を使うエージェント機能を説明しています。またSenseNova-Realitaとの互換性・高速化も掲げています。性能値はREADMEに記載された作者側の報告です。

## 目的・背景

- READMEによると、長尺ロールアウト時の継ぎ目、ちらつき、人物同一性の変化、台詞の反復、音響ノイズと、NVLinkやVRAMを前提とする運用上の制約を解決することを目的としています。

## 依存関係

- READMEはCUDA/Triton/CuTeカーネルを使うと説明しています。詳細な依存パッケージ一覧は、提供されたREADME本文からは確認できません。

## 実行条件

- READMEの説明ではPython 3.11以上とNVIDIA RTX 5090を対象とし、複数GPU構成はPCIe Gen5スイッチを使いNVLinkなしで動作させる構成を掲げています。単一GPU向けの説明もあります。実際の必要GPU数や構成は用途・エンジンによって異なるとされ、README記載の性能を独立検証したものではありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEには「Quick Start & Run」への案内がありますが、提供されたREADME本文には具体的なインストール・起動コマンドが含まれていないため、ここでは再現手順を記載できません。

## 変更履歴

- 2026-12-26: 初回登録
