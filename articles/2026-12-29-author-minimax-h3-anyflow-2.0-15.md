---
name: "MiniMax H3とAnyFlow 2.0を使った15秒動画生成の設定・プロンプト調整記録"
genre: "article"
url: "https://make-profit.net/2026/12/29/genai-lab-284-minimax-h3-15s-0-8mp-4-step-anyflow-2-0-production-line-17min-x10-outfit-swap-rtx-5060-ti-dec-2026/"
published: "2026-12-29"
flags: ["unverified"]
risk_notes: "RTX 5060 Ti 16GB×2、Windows 11などの記事記載環境での生成時間・画質・安定性や、プロンプト調整による改善結果は独立に再現確認されていない。記事の実測値・結果は投稿者の報告として扱う。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/Phantom_202601/status/2137837525473616015"]
fetched_at: "2027-01-01T01:45:04.626206+00:00"
---

# MiniMax H3とAnyFlow 2.0を使った15秒動画生成の設定・プロンプト調整記録

## テーマ

- MiniMax H3 Ref2VとAnyFlow 2.0の4ステップ用LoRAを使った、15秒・0.8MPのローカル動画生成について、設定、歩行プロンプトの調整、生成後の確認と仕上げを記録した記事。

## 著者の主張

- 著者は、RTX 5060 Ti 16GBを2枚搭載したWindows 11 PCで、672×1216・24fps・362コマの生成にAnyFlow 2.0の4ステップ用LoRAとEulerを使用したと記載。記事では生成時間を約17分、RealESRGAN x4plusによる拡大とRIFE v4.26による48fps化を含む仕上げを約16分としている。歩行プロンプトでは足の交代・体重移動・かかとからの着地を記述し、横向き時の脚の前後関係を指定、重複する速度指示を整理したという。これらの時間、画質、成功数は著者の報告。

## 裏取り・注意点

- 公式NVlabs/AnyFlow READMEは、AnyFlow 2.0の公開とMiniMax-H3の対応を記載している。記事にある特定のPCでの速度、画質、安定性およびプロンプト改善の効果は、記事中の投稿者報告であり独立実測ではない。公式資料で確認できる対応関係は、記事の個別設定や結果を保証するものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文・公開日: https://make-profit.net/2026/12/29/genai-lab-284-minimax-h3-15s-0-8mp-4-step-anyflow-2-0-production-line-17min-x10-outfit-swap-rtx-5060-ti-dec-2026/
公式AnyFlow README: https://github.com/NVlabs/AnyFlow/blob/main/README.md
MiniMax公式H3モデルカード: https://huggingface.co/MiniMaxAI/MiniMax-H3

## 変更履歴

- 2027-01-01: 初回登録
