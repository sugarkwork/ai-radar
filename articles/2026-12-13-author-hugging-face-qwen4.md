---
name: "Hugging Face上のQwen4無検閲版コピーのダウンロード集計とカウンターの注意点"
genre: "article"
url: "https://maccus.fr/en/qwen4-uncensored-downloads/"
published: "2026-12-13"
flags: ["unverified"]
risk_notes: "数値は著者が2026-12-13にHugging Face Models APIを照会した集計であり、独立した再集計は未確認。対象はリポジトリ名にQwen4-35B-A3Bを含む公開リポジトリで、「uncensored」等の名前による分類には漏れがあり得る。Hugging Faceの説明上、通常のリポジトリとGGUFではダウンロードカウントの対象ファイルが異なるため、81倍は利用者数や単純に同条件の取得回数を比較した値ではない。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/rS_alonewolf/status/2131929761719169456"]
fetched_at: "2026-12-27T05:57:07.407886+00:00"
---

# Hugging Face上のQwen4無検閲版コピーのダウンロード集計とカウンターの注意点

## テーマ

- Qwen4-35B-A3BのHugging Face公開リポジトリについて、公式リポジトリと「uncensored」「abliterated」「heretic」等を名乗る派生リポジトリのダウンロード集計を比較し、カウンターの意味と集計範囲の限界を解説する記事。

## 著者の主張

- 著者は2026年12月13日のModels API照会で、モデル名を含む公開リポジトリ3,370件、合計約8,880万ダウンロード要求、「uncensored」等の名前を含む1,048件で約3,700万、Qwen公式の2リポジトリで455,514と報告し、見出しで約81対1と比較している。記事中で、これらは人ではなくファイル要求のカウントと説明している。

## 裏取り・注意点

- 記事はHugging Faceのダウンロード統計文書を根拠に、標準的なリポジトリは既定のquery fileへの要求を数え、GGUFは各GGUFファイルへの要求を数えると説明している。そのため記事自身も81対1を要求数の比較として扱い、人数を示す値ではないと注意している。集計値は著者のAPI照会結果であり、独立した再集計は未確認。「uncensored」等の語をリポジトリ名に含むものを数える分類で、別名の派生物を含まない可能性も記事に記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Marc Winer, MACCUS, “Uncensored Qwen4 copies outdraw Alibaba’s own 81 to 1 on Hugging Face” (2026-12-13公開、2026-12-26更新)。記事内の根拠としてHugging Face Models APIの集計とModels Download Stats文書を参照。

## 変更履歴

- 2026-12-27: 初回登録
