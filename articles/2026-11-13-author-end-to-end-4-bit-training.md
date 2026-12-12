---
name: "End-to-End 4-Bit Training"
genre: "article"
url: "https://thinkingmachines.ai/blog/end-to-end-4-bit-training/"
published: "2026-11-13"
flags: ["unverified"]
risk_notes: "記事の説明と速度向上の数値は著者側の報告で、独立検証は未確認。再現に必要な実装の詳細も記事だけでは揃わず、実用性・再現性は未確認。"
type: "article"
added: "2026-12-12"
first_seen: "2026-12-12"
sources: ["https://x.com/NVIDIAAI/status/2121382664720863533"]
fetched_at: "2026-12-12T19:23:19.007673+00:00"
---

# End-to-End 4-Bit Training

## テーマ

- 大規模モデルの学習で、低精度演算の速度・メモリ上の利点と量子化誤差の影響をどう両立させるか。

## 著者の主張

- Thinking Machines Labの著者は、Inkling 2 Smallの学習で、順方向の専門家層にNVFP4を使い、専用カーネルで補強したと説明している。逆方向にはMXFP8を用い、再量子化と確率的丸めで勾配の偏りを抑えたという。また、計算を高速化した後に顕在化したボトルネックに対し、GPU通信の量子化も行ったと述べる。記事では、最大規模の学習ジョブで、全面的なMXFP8学習と比べて事前学習の壁時計時間を8%、RLを20%短縮したと報告している。これらは著者側の説明・報告である。

## 裏取り・注意点

- 記事は2026-11-13公開。記載された数値形式の使い分けと学習上の設計判断は記事本文で確認できる。独立した実測や実用性・再現性は未確認。記事には専用カーネルの実装や全設定など再現に必要な詳細が揃っているとは確認できないため、報告された速度向上を一般的な効果として扱わないこと。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Thinking Machines Lab, “End-to-End 4-Bit Training” (2026-11-13): https://thinkingmachines.ai/blog/end-to-end-4-bit-training/

## 変更履歴

- 2026-12-12: 初回登録
