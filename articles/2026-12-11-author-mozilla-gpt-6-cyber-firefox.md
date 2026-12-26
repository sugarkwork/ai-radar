---
name: "MozillaがGPT‑6 CyberでFirefoxの脆弱性を検出・検証した事例"
genre: "article"
url: "https://openai.com/business/customer-stories/mozilla-firefox-security/"
published: "2026-12-11"
flags: ["unverified"]
risk_notes: "脆弱性の件数や誤検知率に関する記述はOpenAIの事例記事およびMozilla担当者の説明に基づく。独立した検証結果はこの記事では示されていない。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/TiagerBao/status/2132271527135682988"]
fetched_at: "2026-12-26T20:55:54.682662+00:00"
---

# MozillaがGPT‑6 CyberでFirefoxの脆弱性を検出・検証した事例

## テーマ

- MozillaがGPT‑6 Cyberを用いてFirefoxの脆弱性を調査し、再現テストと人手のレビューを通じて確認するワークフローを紹介するOpenAIの事例記事。

## 著者の主張

- 記事によると、各調査対象は独立した仮想マシンで実行され、エージェントがFirefoxのソースコードとMozillaのファジングツールを使って脆弱性の仮説を検証する。再現可能なテストケースなどの決定的な確認を通過した後、別のエージェントが妥当性と深刻度を確認する。提案パッチはブラウザーエンジニアが評価・修正し、別のエンジニアによるレビューを経て統合される。OpenAIは約3週間で146件、そのうち17件が高深刻度だったと報告している。

## 裏取り・注意点

- 手順と件数はOpenAIの公式事例記事に記載された内容として確認した。記事はOpenAIによる事例紹介であり、件数や誤検知率について独立した検証資料は示していない。記事中の担当者の評価は当人の説明として扱う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- OpenAI, “How Mozilla used GPT‑6 Cyber to find 146 Firefox bugs” (2026-12-11): https://openai.com/business/customer-stories/mozilla-firefox-security/

## 変更履歴

- 2026-12-26: 初回登録
