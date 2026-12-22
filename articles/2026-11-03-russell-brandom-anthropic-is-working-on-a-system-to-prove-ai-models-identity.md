---
name: "Anthropic is working on a system to prove AI models’ identity"
genre: "article"
url: "https://techcrunch.com/2026/11/03/anthropic-is-working-on-a-system-to-prove-ai-models-identity/"
published: "2026-11-03"
author: "Russell Brandom"
flags: ["unverified"]
risk_notes: "FlashProveは研究プロトタイプ。軽量なのは主に検証側で、証明生成には大きな計算資源が必要。記事が紹介する初期版と現行READMEでは検証方式が異なる。実用性・再現性は独立に確認していない（unverified）。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/tetumemo/status/2134114014846390432"]
fetched_at: "2026-12-22T15:03:16.331991+00:00"
---

# Anthropic is working on a system to prove AI models’ identity

## テーマ

- AI提供者が事前にコミットしたモデルと、提示された入力・出力の整合性を暗号学的な証明で検証する provable inference の研究紹介。モデルの重みを公開せずに検証できる設計を扱う。

## 著者の主張

- TechCrunchのRussell Brandomは、FlashProveが安価なモデルへの無断差し替えなどを検出する用途を想定し、公開されたモデルの指紋と証明を照合すると紹介している。検証は利用者側の端末でも可能な設計で、技術仕様とコードが公開されていると報じる。

## 裏取り・注意点

- Anthropicの初期研究記事は、コミットメント・入力・出力を使う検証と重みの非公開を説明している。著者側の評価ではLlama 4 Maverickの1,024トークンの窓につき1トークンを証明し、検証はCPUで17〜21秒。証明生成はH100と大量のホストメモリを用いる。これらは独立実測ではない。現行READMEでは丸めたモデルのスコアを検証する方式も説明され、通常の合格は完全一致を意味しない。初期版0.16.0との証明互換性はない。公式リポジトリは保守対象外と表示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- TechCrunch記事 https://techcrunch.com/2026/11/03/anthropic-is-working-on-a-system-to-prove-ai-models-identity/ | Anthropic初期研究記事 https://www.anthropic.com/research/provable-inference | 公式README https://github.com/anthropics/FlashProve

## 変更履歴

- 2026-12-22: 初回登録
