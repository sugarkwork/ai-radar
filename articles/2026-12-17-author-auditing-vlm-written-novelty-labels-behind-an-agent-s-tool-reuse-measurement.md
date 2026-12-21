---
name: "Auditing VLM-Written Novelty Labels Behind an Agent's Tool-Reuse Measurement"
genre: "eval"
url: "https://arxiv.org/abs/2612.29692"
published: "2026-12-17"
flags: []
type: "article"
added: "2026-12-21"
first_seen: "2026-12-21"
risk_notes: ""
sources: ["https://x.com/arnaudmercier/status/2134888364859858966"]
fetched_at: "2026-12-21T06:30:00.666056+00:00"
---

# Auditing VLM-Written Novelty Labels Behind an Agent's Tool-Reuse Measurement

## テーマ

- ARC-AGI-3の各レベルをVLMで既知・再構成・新規に分類し、エージェントの自作ツール再利用率を比較する際、ラベルの作成者によって結論が変わるかを調べた研究。

## 著者の主張

- 著者らは初期フレームと補助情報から付けたラベルを固定し、ラベルを見ていない人間5名、別のVLM、固定プロンプトでの再実行で監査した。ツールの約4分の1が再利用されたが、既知レベルで再利用を優先するかは結論に至らなかった。元のラベルでは比較値は77%対78%だった。

## 裏取り・注意点

- 論文によると、人間とVLMの一致度（Cohenのκ）は0.27〜0.67、人間同士では0.15〜0.52。中間カテゴリーを比較から除くため、ラベルの出所によって179件中90〜147件が比較対象になった。単一ベンチマークの著者報告であり、独立再現は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Guoほか、arXiv:2612.29692v1（2026-12-17）。https://arxiv.org/abs/2612.29692

## 変更履歴

- 2026-12-21: 初回登録
