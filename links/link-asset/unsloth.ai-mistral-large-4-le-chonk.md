---
name: "Mistral Large 4 (Le Chonk) をローカルで実行するガイド"
genre: "link-asset"
url: "https://unsloth.ai/docs/models/mistral-large-4"
pricing: "unknown"
pricing_detail: "ガイドの閲覧とGGUFの配布について、ページ上に料金の記載を確認できず。モデルはMistral Ecosystem Open-Weight Licenseで提供される。"
signup_required: false
flags: ["unverified"]
risk_notes: "Mac Studioを含む256GB RAM環境に1-bit量子化が収まるとの記載はガイド提供者の説明。実際の速度や個別環境での動作は確認していない。公式ページは1-bit UD-IQ1_Sを233GB、top-1 agreementを90.6%と記載しており、投稿文の「91%」は丸めた値。"
type: "link"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/UnslothAI/status/2115812784189620265"]
fetched_at: "2026-11-29T07:19:46Z"
---

# Mistral Large 4 (Le Chonk) をローカルで実行するガイド

## 目的

- Mistral Large 4のGGUFをUnslothまたはllama.cppでローカル実行するための手順と、量子化ごとの容量・メモリ要件を案内するガイド。

## 何ができるか

- Unsloth Desktopまたはllama.cppでGGUFを使う手順を示し、モデルをローカルチャットサーバーとして起動するコマンド例を掲載。ガイドによると、最小のUD-IQ1_Sは約233GBで、256～270GBの総メモリが目安。UD-Q2_K_XLは約378GBで、例ではコンテキスト長32Kを指定している。Unslothの量子化ベンチマーク表ではUD-IQ1_Sのtop-1 agreementは90.6%。この数値は配布者の報告。

対応言語: モデルの文章入出力は160以上の言語に対応するとUnslothのガイドが説明。対応言語の全リスト、および各言語・機能別の条件は確認できていない。（出典: https://unsloth.ai/docs/models/mistral-large-4）
日本語対応: 日本語を含む個別の言語対応はガイド本文で明記されていないため不明。160以上の言語対応という説明だけでは日本語対応を確定できない。（出典: https://unsloth.ai/docs/models/mistral-large-4）

## 料金

- ガイドおよび配布ページ上で、GGUFの料金は確認できない。モデルカードはMistral Ecosystem Open-Weight Licenseと記載。

## 登録の要否

- ガイド本文と公開されているモデルカードの閲覧にログインは求められない。

## 変更履歴

- 2026-12-04: 初回登録
