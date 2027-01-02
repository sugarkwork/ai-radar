---
name: "Salesforce SOV-Omni-1-Mini：音声理解・推論モデルの紹介"
genre: "article"
url: "https://huggingface.co/blog/salesforce-sovereign-intelligence/sov-omni-1-mini"
published: "2026-12-03"
flags: ["unverified"]
risk_notes: "記事のベンチマーク順位・スコアと用途上の効果は、著者およびリンク先の評価者による報告であり、この記事の確認では独立再測定していない。モデルカードは英語のみ、入力音声に対してテキストまたはツール呼び出しを出力し、音声応答には別のTTSが必要と説明している。記載された利用手順の実機再現は未確認。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/DailyAITechNews/status/2130100301310930963"]
fetched_at: "2027-01-02T06:36:46.233781+00:00"
---

# Salesforce SOV-Omni-1-Mini：音声理解・推論モデルの紹介

## テーマ

- Salesforce Missionforce Sovereign AI teamによる、音声理解・推論モデルSOV-Omni-1-Miniと音声エージェント構築の紹介。

## 著者の主張

- 記事は、音声認識と推論を一つのモデルで扱い、音声による依頼からツールを呼び出してCRM記録を更新する用途や、任意のTTSと組み合わせた音声エージェントを構築できると説明する。記事掲載のベンチマーク順位・スコアは提供側が紹介する報告である。

## 裏取り・注意点

- Salesforceのモデルカードは、16 kHz音声とテキスト文脈を入力し、テキストまたはツール呼び出しを出力すると記載している。音声は生成せず、英語のみで、ユーザーのターン終了後に応答する仕様。モデルカードにはvLLMまたはTransformersの利用例と音声エージェント用cookbookの起動手順が掲載されている。

対応言語: 音声入力の対応言語は英語。モデルカードは英語音声データで学習したと説明している。（出典: https://huggingface.co/salesforce-sovereign-intelligence/SOV-Omni-1-Mini）
日本語対応: 日本語音声入力には対応しない。モデルカードは音声対応を英語のみと明記している。（出典: https://huggingface.co/salesforce-sovereign-intelligence/SOV-Omni-1-Mini）

## 出典

- [記事（公開日・構成・ベンチマーク報告）](https://huggingface.co/blog/salesforce-sovereign-intelligence/sov-omni-1-mini) / [Salesforce公式モデルカード（仕様・利用例・制限事項）](https://huggingface.co/salesforce-sovereign-intelligence/SOV-Omni-1-Mini)

## 変更履歴

- 2027-01-02: 初回登録
