---
name: "富岳を超えて：1000GPU超の計算基盤「Gaggle Cluster 2」を構成する技術"
genre: "article"
url: "https://zenn.dev/turing_motors/articles/60be102bac7cb4"
published: "2026-12-11"
flags: ["unverified"]
risk_notes: "Gaggle Cluster 2は記事公開時点で構築中、稼働開始予定は2027年3月末。性能値、国内最大という位置づけ、コストや学習規模への効果は著者側の説明であり、独立した検証は確認できていない。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ymg_aq/status/2131302738130825536"]
fetched_at: "2026-12-27T18:55:05.322719+00:00"
---

# 富岳を超えて：1000GPU超の計算基盤「Gaggle Cluster 2」を構成する技術

## テーマ

- チューリングの自動運転・フィジカルAI開発を支えるGPU計算基盤と、構築中のGaggle Cluster 2の背景・全体構成。

## 著者の主張

- 著者は、Gaggle Cluster 2をNVIDIA HGX B300 960基とAMD Instinct MI355X 64基、合計1,024基で構成し、FP16/BF16の疎性なし理論演算性能を約2.32 EFLOPSと説明している。RoCEv2マルチプレーンネットワーク、合計10 PiBの2層ストレージ、ラックあたり約100 kWの電力・L2A液冷など、動画学習を意識した構成も紹介。記事では、2027年3月末の稼働を予定としている。

## 裏取り・注意点

- 記事本文で確認できるのは著者による構成・計画・効果の説明。クラスタは記事公開時点で構築中で、性能値や「富岳を超える」「国内最大」の比較、コスト優位、学習量への効果について独立した実測・検証は確認できていない。ネットワークやストレージの細部は後続記事で扱うと記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 一次資料: [Tech Blog - Turing（Zenn）](https://zenn.dev/turing_motors/articles/60be102bac7cb4)

## 変更履歴

- 2026-12-27: 初回登録
