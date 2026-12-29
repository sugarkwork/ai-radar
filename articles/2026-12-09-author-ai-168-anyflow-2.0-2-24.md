---
name: "生成AI研究室(168) 番宣をAnyFlow 2.0で作り直した——クリスマス特別編 第2版、24秒"
genre: "video-gen"
url: "https://make-profit.net/2026/12/09/genai-lab-168-running-woman-series-christmas-promo-v2-anyflow-2-0-4-step-24s-three-8s-cuts-empty-white-start-short-positive-prompt-exit-yuka-yui-voices-separated-vs-turbo-10-step-version-rtx-5060-ti-d/"
published: "2026-12-09"
flags: ["unverified"]
risk_notes: "Turbo版との品質比較は同一条件の対照実験ではなく、仕草・声の棲み分け・台詞再現の評価は作者本人の評価。記事によると当該動画はAnyFlow 2.0のbasis headが適用されない状態で生成されており、公式PRも修正前の実装でbasis headが適用されなかったと説明している。記事の設定を再現した場合、修正前後で出力条件が異なる可能性がある。"
type: "article"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/Phantom_202601/status/2130331716598526046"]
fetched_at: "2026-12-29T01:45:05.776957+00:00"
---

# 生成AI研究室(168) 番宣をAnyFlow 2.0で作り直した——クリスマス特別編 第2版、24秒

## テーマ

- MiniMax H3 Ref2VA int8とAnyFlow 2.0の4ステップ設定で、クリスマス番宣を8秒×3カット、計24秒に作り直した作者の制作記録。カット構成、生成環境、設定、退場カットのプロンプト調整例を掲載している。

## 著者の主張

- 作者は採用映像について、従来のTurbo版より仕草、2人の声の棲み分け、台詞再現が良いと評価。退場カットでは、禁止事項や秒ごとの指定を重ねた長いプロンプトで話者混同と台詞の繰り返しが起き、必要な動作を短い肯定形で指定した版を採用したと報告している。作者自身、プロンプトの長さだけが失敗の原因とは断定していない。

## 裏取り・注意点

- 記事にはComfyUI 0.47.0、RTX 5060 Ti 16GB、AnyFlow 2.0 LoRAと4-step設定、Euler・CFG 1.0、映像/音声shift 12/3などの条件が記載されている。作者の品質評価は同一プロンプト・参照・seedによるTurboとの比較ではない。記事の続報およびNVlabs公式PR #21によると、この動画の生成時点ではbasis headが適用されていなかった。PRは修正がマージされたことと、修正後の確認結果を説明している。実用性・再現性は独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 対象記事（公開日・制作設定・作者の評価と報告）: https://make-profit.net/2026/12/09/genai-lab-168-running-woman-series-christmas-promo-v2-anyflow-2-0-4-step-24s-three-8s-cuts-empty-white-start-short-positive-prompt-exit-yuka-yui-voices-separated-vs-turbo-10-step-version-rtx-5060-ti-d/

NVlabs/AnyFlow公式PR #21（basis head修正の説明）: https://github.com/NVlabs/AnyFlow/pull/21

## 変更履歴

- 2026-12-29: 初回登録
