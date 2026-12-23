---
name: "Muse-Glimmer-1.5-30B-GSQ-RCO-CHiPS-Abliterated-GGUF"
genre: "other"
url: "https://huggingface.co/Kujirachan/Muse-Glimmer-1.5-30B-GSQ-RCO-CHiPS-Abliterated-GGUF"
model: "Kujirachan/Muse-Glimmer-1.5-30B-GSQ-RCO-CHiPS-Abliterated-GGUF"
license: "apache-2.0"
flags: ["malicious", "unverified"]
risk_notes: "モデルカードは、元モデルが拒否する依頼にも応答し、有害・攻撃的・不正確な内容を生成する可能性があると明記しています。 拒否低減・回答率・評価値は配布者の報告です。派生版の行動確認は小規模なスポットチェックで、記載された一部の用途や条件は個別に再評価されていません。配布者は有害・攻撃的・不正確な内容を生成し得ると記載しています。この派生モデル固有の必要メモリ、対応ランタイム版、実行コマンドはモデルカードから確認できません。"
downloads: 9380
likes: 13
created: "2026-12-22"
updated: "2026-12-22"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/zapabob_ouj/status/2135560726916059587"]
fetched_at: "2026-12-23T14:17:05.411472+00:00"
---

# Muse-Glimmer-1.5-30B-GSQ-RCO-CHiPS-Abliterated-GGUF

## 出来ること

- Muse-Glimmer-1.5-30Bをベースに、拒否動作を減らす目的でCHiPSを適用したGGUFモデルです。モデルカードではIQ2_XS、IQ2_S、IQ3_XXS、IQ3_Sの4種類を配布すると説明しています。拒否低減などの評価値は配布者の報告です。

## 目的・背景

- 配布者は、既存のGSQ-RCO量子化モデルにCHiPSによる編集を適用し、元モデルが拒否する依頼にも応答しやすくすることを目的として説明しています。配布者の説明ではMetaやISTA-DASLabの公式リリースではありません。

## 収録ファイル

- モデルカード記載のGGUFはIQ2_XS、IQ2_S、IQ3_XXS、IQ3_Sの4ファイルです。補助ファイルとしてREADME.md、LICENSE、.gitattributes、SHA256SUMS.txtも記載されています。

## 実行条件

- モデルカードはGGUF形式とllama.cpp関連タグを記載していますが、この派生モデルの実行条件や必要ハードウェアの詳細は明記していません。実機での動作は未確認です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードには具体的な実行手順の記載が確認できません。利用前に配布元のモデルカードとライセンスを確認してください。

## 変更履歴

- 2026-12-23: 初回登録
