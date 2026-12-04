---
name: "Unslothで独自のDecision Modelを学習するガイド"
genre: "article"
url: "https://unsloth.ai/docs/basics/train-your-own-decision-model-with-unsloth"
published: "2026-10-07"
flags: ["unverified"]
risk_notes: "精度・VRAM・学習時間はUnslothが示すベンチマーク値で、独立した再現結果は確認していない。"
type: "article"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/UnslothAI/status/2107868866361930236"]
fetched_at: "2026-11-29T03:40:48.593312+00:00"
---

# Unslothで独自のDecision Modelを学習するガイド

## テーマ

- Unslothを使い、QwenなどのLLMを、入力に対して指定された質問や選択肢を評価し、回答と確率を返すdecision modelにファインチューニングするガイド。データ形式、学習、評価、確率の較正、保存、Decision APIでの利用まで説明する。

## 著者の主張

- Unslothは、Qwen3.5-0.8Bで4GB VRAM、Qwen3.5-2Bで8GB VRAMなどの学習例を掲載し、テスト精度や学習時間を報告している。これらはUnslothが示した値である。ガイドには、学習データのstate・questions・gold形式、学習設定、holdoutでの評価と較正、モデルの保存とAPI利用の手順がある。

## 裏取り・注意点

- 公式ガイドで、decision modelの仕組み、データ形式、コード例、評価・較正と利用手順を確認した。精度・VRAM・学習時間は配布元のベンチマーク報告であり、独立検証は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Unsloth公式ガイド: https://unsloth.ai/docs/basics/train-your-own-decision-model-with-unsloth
Unsloth公式GitHubリリース（2026-10-07）: https://github.com/unslothai/unsloth/releases

## 変更履歴

- 2026-12-04: 初回登録
