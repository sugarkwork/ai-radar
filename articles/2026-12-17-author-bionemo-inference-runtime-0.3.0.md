---
name: "BioNeMo Inference Runtime 0.3.0 リリースノート"
genre: "article"
url: "https://docs.nvidia.com/bionemo/inference-runtime/release-notes/0.3.0"
published: "2026-12-17"
flags: ["unverified"]
risk_notes: "投稿には公開日を2026-12-20と記載しているが、指定された公式リリースノートには2026-12-17とある。本文では公式資料の日付を採用する。リリースノートの記載は公式説明であり、独立した実機再現の確認を示すものではない。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/peter_xie3/status/2135022883281801671"]
fetched_at: "2026-12-21T16:24:08.155409+00:00"
---

# BioNeMo Inference Runtime 0.3.0 リリースノート

## テーマ

- NVIDIA BioNeMo Inference Runtime（BioIR）0.3.0の互換性、インストール方法、既定動作、性能改善、修正内容をまとめた公式リリースノート。

## 著者の主張

- NVIDIAの説明では、BioIR 0.3.0はVera Rubin GPUに対応し、同環境ではR615ドライバーを必要とする。データパイプラインを使う場合のインストールは `pip install "bionemo-ir[all]"` に変更され、モデルのみの基本インストールは `pip install bionemo-ir`。ProtenixとOpenFold3では `frame_reuse_period` が既定で `"auto"` になり、サンプリングステップ数が100、150、200、400の場合に出力が変わることがある。公式ノートは `frame_reuse_period = 0` で厳密なサンプラーに戻せるとしている。これらはリリースノートに記載された変更・説明であり、独立した性能測定や実機再現の結果としては扱わない。

## 裏取り・注意点

- 指定された公式リリースノートを確認。公式記載の公開日は2026-12-17で、投稿の2026-12-20とは一致しない。記事にはPyTorch 2.13などの依存要件、Vera RubinのR615ドライバー要件、データパイプライン利用時に `[all]` を指定する変更、およびサンプラー既定値の変更が記載されている。実行環境に応じた実用性や再現性はここでは独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- NVIDIA公式「0.3.0」リリースノート: https://docs.nvidia.com/bionemo/inference-runtime/release-notes/0.3.0

## 変更履歴

- 2026-12-22: 初回登録
