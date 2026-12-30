---
name: "Autoregressive Models Represent Multi-Token Numbers as Place-Scaled Helices"
genre: "article"
url: "https://arxiv.org/abs/2612.45987"
published: "2026-12-29"
flags: ["unverified"]
risk_notes: "論文の相関および活性介入による効果は著者らの報告。独立した再現性や実用性は確認していない。"
type: "article"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/arnaudmercier/status/2138329116080230614"]
fetched_at: "2026-12-30T22:01:36.428543+00:00"
---

# Autoregressive Models Represent Multi-Token Numbers as Place-Scaled Helices

## テーマ

- 大きな数値が複数トークンに分割される場合に、言語モデルが数値情報をどのように表現するかを調べた研究。

## 著者の主張

- 著者らは、数値全体を最後のトークンの隠れ状態だけから読む従来の見方を検討し、トークンごとの隠れ状態を分析したと述べている。各トークンに同じ螺旋構造があり、螺旋の周期は桁位置に応じて拡大する構造を「Place-Scaled Helix」と名付けたという。また、この構造は従来の構造より数値表現との相関が高く、モデル活性への介入で出力桁が変わったと報告している。

## 裏取り・注意点

- arXivの論文要旨と書誌情報を確認。対象は単一桁・複数桁トークナイザー、LLMおよびVLMの算術タスクと記載されている。相関や介入効果は著者らの報告であり、独立実測や再現性は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2612.45987

## 変更履歴

- 2026-12-30: 初回登録
