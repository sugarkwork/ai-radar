---
name: "AnyFlow 2.0のMiniMax H3用4ステップLoRAとComfyUI設定"
genre: "article"
url: "https://vfx-desk.com/articles/anyflow-20-4-step-distillation-lora-for-minimaxh3"
published: "2026-12-09"
flags: ["unverified"]
risk_notes: "記事に記載された手順・設定の実機での再現性は未確認。NVlabsの該当ブランチREADMEは今回開けず、記事中のREADME由来とされる仕様や設定を独立に照合できていない。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/VFXDESK/status/2132571933984301451"]
fetched_at: "2026-12-26T14:58:55.960007+00:00"
---

# AnyFlow 2.0のMiniMax H3用4ステップLoRAとComfyUI設定

## テーマ

- MiniMax H3向けAnyFlow 2.0の4ステップLoRAをComfyUIで使うためのノード導入、モデル配置、ワークフロー設定。

## 著者の主張

- 記事は、T2VAが文字から、Ref2VAが画像・動画参照から音声付き動画を生成する4ステップLoRAだと説明し、ComfyUI v0.47.0以降、NVlabsのanyflow2-comfyuiブランチ、H3のモデル一式、対応する.pt形式のLoRAを使う手順を掲載している。T2VAワークフロー例は1344×768、124フレーム、24fps、SamplerCustomのeuler、CFG 1.0、映像shift 12.0・音声shift 3.0と記載。記事ではLoRAを変換せず.ptのまま読み込めるとしている。これらは記事の説明であり、独立した実測結果ではない。

## 裏取り・注意点

- 記事の公開日はページ上で2026-12-09と確認。NVlabsの公式GitHubリポジトリは特定できたが、該当ブランチのREADMEページは今回取得できず、記事の設定や互換条件を項目ごとに照合できていない。生成・動作確認も未実施。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文: https://vfx-desk.com/articles/anyflow-20-4-step-distillation-lora-for-minimaxh3
NVlabs AnyFlow公式リポジトリ: https://github.com/NVlabs/AnyFlow

## 変更履歴

- 2026-12-26: 初回登録
