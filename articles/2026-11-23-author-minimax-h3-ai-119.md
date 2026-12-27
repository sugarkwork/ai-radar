---
name: "MiniMax H3の足音を音声後処理で差し替える手順（生成AI研究室119）"
genre: "article"
url: "https://make-profit.net/2026/11/23/genai-lab-119-minimax-h3-washroom-10s-carry-folded-change-take-off-jacket-hold-hands-at-skirt-hook-six-reference-sheets-00132-to-00139-adopted-shoe-like-footsteps-not-fixed-by-prompt-replaced-by-synth/"
published: "2026-11-23"
flags: ["unverified"]
risk_notes: "処理結果の採用と聴取評価は記事著者の報告で、独立実測ではない。記載された処理の実用性・再現性は未確認。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Phantom_202601/status/2124692434257154279"]
fetched_at: "2026-12-27T06:58:07.793185+00:00"
---

# MiniMax H3の足音を音声後処理で差し替える手順（生成AI研究室119）

## テーマ

- MiniMax H3で生成した洗面所の映像に残った靴音を、映像を維持して音声後処理で差し替えた制作例。

## 著者の主張

- 著者は、否定形・無音指定・肯定形のプロンプトでも今回の条件では靴音が残ったため、採用した映像の1.0〜5.55秒を擬似フォーリーに置換したと報告。下地に90〜650Hzの帯域ノイズを使い、接地音7回を各0.20〜0.24秒、650〜3,400Hzの帯域ノイズとsin²包絡で配置。入り0.15秒、出0.20秒のコサイン形クロスフェードを設定し、着替えを置く布音も追加したという。著者は修正版を採用し、映像ストリームのSHA256が元と一致したと記載している。

## 裏取り・注意点

- 記事本文には、処理区間・音の帯域・接地時刻・包絡・クロスフェードなど再現に使える設定が掲載されている。靴音が残ったことや処理後の評価は著者自身の報告で、独立した動作確認・評価は未確認。記事は、置換区間の元の衣擦れも作り直しており、接地時刻は当該カットに合わせた値としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [生成AI研究室(119) 記事](https://make-profit.net/2026/11/23/genai-lab-119-minimax-h3-washroom-10s-carry-folded-change-take-off-jacket-hold-hands-at-skirt-hook-six-reference-sheets-00132-to-00139-adopted-shoe-like-footsteps-not-fixed-by-prompt-replaced-by-synth/)

## 変更履歴

- 2026-12-27: 初回登録
