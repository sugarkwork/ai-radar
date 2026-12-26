---
name: "Combatting adversarial distillation"
genre: "article"
url: "https://openai.com/index/combatting-adversarial-distillation/"
published: "2026-11-20"
flags: ["unverified"]
risk_notes: "評価値と防御効果はOpenAIが記載した内部評価の報告であり、独立した再現確認はしていない。記事は2026-11-20公開。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/NFT_Chen/status/2123865545426850161"]
fetched_at: "2026-12-26T04:28:49.793907+00:00"
---

# Combatting adversarial distillation

## テーマ

- 敵対的蒸留が元モデルの安全策を伴わずに能力を移転しうるリスクと、OpenAIが説明する検出・防御策。

## 著者の主張

- OpenAIは、推論トレースの抽出を抑えるモデル訓練、入力・出力分類器、API制御と、協調した抽出キャンペーンの調査・執行を組み合わせていると説明する。記事では、他のモデル開発者向けに、応答やツール引数を含む対話全体での推論保護、成功した抽出攻撃の回帰テスト化、リクエスト単位とキャンペーン単位の対策の併用、展開パートナーとの連携を挙げる。これらは記事著者の説明・提案である。

## 裏取り・注意点

- 記事は2026-11-20付のOpenAI公式資料。内部評価では、適応型ブラックボックス評価における過去リクエストの推論抽出成功率を、GPT-6 Astraの従来 safeguards で54.0%、GPT-6.2 Astraの更新後 safeguards で0.2%と報告している。これは記事内で報告された評価結果で、独立実測や第三者による再現確認ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- OpenAI, “Combatting adversarial distillation” — https://openai.com/index/combatting-adversarial-distillation/

## 変更履歴

- 2026-12-26: 初回登録
