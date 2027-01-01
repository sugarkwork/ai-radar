---
name: "What Models Leave Behind: Building Richer CoT Traces from Answers and Actions"
genre: "article"
url: "https://arxiv.org/abs/2612.46337"
published: "2026-12-29"
flags: ["unverified"]
risk_notes: "論文中の評価値は著者らの報告であり、独立した再現・検証は確認していない。実運用での効果や再現性も未確認。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/arnaudmercier/status/2138843899904860328"]
fetched_at: "2027-01-01T05:06:34.009450+00:00"
---

# What Models Leave Behind: Building Richer CoT Traces from Answers and Actions

## テーマ

- ブラックボックスの言語モデルから、最終回答やツール履歴だけでは欠けやすい計画上の判断と実行過程を集め、根拠を追跡できるプロセス教師信号にまとめるRECASTを紹介する論文。

## 著者の主張

- 著者らは、計画段階で要件解釈・方式比較・構成分解・テスト設計など7種の活動を質問形式で引き出し、候補・計算・却下理由を最終計画とともに保存する。実行中は行動、観測、次の判断を記録し、ツール呼び出しと戻り値も対応付ける。計画と実行を別々に再構成し、元の応答やツール記録との照合・修正を経て統合する。著者らは評価で、最終計画に不完全にしか残らなかった命題や実行事実の回復率を報告している。

## 裏取り・注意点

- arXiv本文で手法の工程と評価設定を確認した。評価値や有効性は論文著者の主張で、独立実測ではない。手順の実用性、異なるモデルや環境での再現性は未確認。論文ページから著者らのRECAST-CoTリポジトリへのリンクも確認できるが、この候補は論文記事として扱う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文本文・書誌情報: https://arxiv.org/abs/2612.46337
HTML本文: https://arxiv.org/html/2612.46337

## 変更履歴

- 2027-01-01: 初回登録
