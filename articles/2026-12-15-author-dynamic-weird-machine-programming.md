---
name: "Dynamic Weird Machine Programming"
genre: "article"
url: "https://openai.com/index/dynamic-weird-machine-programming/"
published: "2026-12-15"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/OrcaCyberHQ/status/2133168597895975143"]
fetched_at: "2026-12-25T22:00:22.475142+00:00"
---

# Dynamic Weird Machine Programming

## テーマ

- 稼働中のターゲットの状態をモデルが調べ、その結果に応じてエクスプロイトの手順を選び直す「dynamic weird machine programming」を解説する。主な事例はNGINX HTTP/2脆弱性の評価。

## 著者の主張

- OpenAIのDave Aitelは、GPT‑6 Cyberに対象の調査・結果の解釈・次の操作の選択を任せ、ライブメモリリーダーから得た情報とNGINXソースコードを利用したと説明する。OpenAIのRocky Linux高負荷テストでは、固定ロジックのエクスプロイトは観測した全実行で停止し、モデル駆動のものは同条件で全実行コード実行に至ったと報告している。これらは記事著者による報告で、独立した実測結果ではない。

## 裏取り・注意点

- 公式記事には、モデルが対象を検査し、結果に応じて次の操作を選択するという手法の説明と、テスト条件・著者報告の結果が記載されている。手順の出典として記事自体を採用する。記事は再現に必要な完全な実装や詳細な実験データを掲載しておらず、報告された成功率や一般化可能性は独立検証されていない。著者の説明する機能・効果と、確認済みの独立した実測を区別して読むこと。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [OpenAI: Dynamic Weird Machine Programming](https://openai.com/index/dynamic-weird-machine-programming/)

## 変更履歴

- 2026-12-25: 初回登録
