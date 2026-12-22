---
name: "Deep Learning for Siri’s Voice: On-device Deep Mixture Density Networks for Hybrid Unit Selection Synthesis"
genre: "article"
url: "https://machinelearning.apple.com/research/siri-voices"
published: "2017-08-06"
flags: ["unverified"]
risk_notes: "unverified。記事はAppleによる技術説明と評価結果の報告であり、記載手法の独立再現や現行環境での実用性は確認していない。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/arnaudmercier/status/2122424922760724897"]
fetched_at: "2026-12-22T07:59:55.520799+00:00"
---

# Deep Learning for Siri’s Voice: On-device Deep Mixture Density Networks for Hybrid Unit Selection Synthesis

## テーマ

- Siriの音声合成における、deep mixture density network（MDN）を使ったオンデバイスのハイブリッド・ユニット選択方式。

## 著者の主張

- AppleのSiri Teamは、入力テキストから予測した音声特徴を使って音声データベース内の単位を選び、MDNで選択コストを推定し、Viterbi探索とWSOLAによる波形結合で音声を合成する構成を説明している。記事では、iOS 10以降のSiri音声に深層学習を用い、iOS 11向け音声の主観評価で旧音声より好まれたと報告している。評価結果は記事中のAppleによる報告であり、独立評価ではない。

## 裏取り・注意点

- 公式記事に記載された方式・構成・評価報告を確認。実装一式や再現手順の配布を示す記事ではなく、説明された技術の独立再現、現行OSでの利用可能性、評価の再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Apple Machine Learning Research, “Deep Learning for Siri’s Voice: On-device Deep Mixture Density Networks for Hybrid Unit Selection Synthesis.”

## 変更履歴

- 2026-12-22: 初回登録
