---
name: "Mac向けPhospheneのメモリ別機能・利用者ベンチマークとMiniMax H3ライセンスを整理した記事"
genre: "article"
url: "https://x.com/Phantom_202601/status/2123186078610055596"
published: "2026-11-19"
flags: ["unverified"]
risk_notes: "記事中のベンチマークはPhosphene README等に基づく利用者集計として紹介されているが、集計方法は記事著者も未確認としている。実機での再現性や個々の環境での所要時間は未確認。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Phantom_202601/status/2123186078610055596"]
fetched_at: "2026-12-24T09:24:27.561203+00:00"
---

# Mac向けPhospheneのメモリ別機能・利用者ベンチマークとMiniMax H3ライセンスを整理した記事

## テーマ

- PhospheneをApple Silicon Macで利用する際のメモリ別機能、記事がREADME由来として紹介する生成時間の利用者中央値、MiniMax H3 Community Licenseの対象地域を整理した解説。

## 著者の主張

- 著者は、PhospheneがApple Silicon向けにLTX-2.5とMiniMax H3を扱い、搭載メモリにより利用できるモデル機能が異なると説明する。記事では5秒のLTX-2.5 Balancedについて、M4 16GBで中央値10分40秒、M4 Pro 48GBで6分、M4 Max 64GBで3分という利用者集計を紹介。また、H3ライセンスの除外地域をEU・英国・韓国・米国とし、日本は対象地域に含まれると述べる。これらは記事著者による資料整理・報告であり、独立した実機計測ではない。

## 裏取り・注意点

- Phosphene公式サイトはH3のメモリ階層とベンチマークを掲載し、H3 Community Licenseと対象地域について案内している。Hugging Face上のOpenVDNモデル配布ページにあるLICENSEも一次資料として確認した。記事著者は自身での動作確認・生成物の品質評価をしていないと明記し、利用者中央値の集計方法も未確認としている。したがって、掲載値は報告された集計値として読み、同じ環境での再現を保証するものではない。FreeVideo READMEもコードのApache 2.0とH3重みのCommunity Licenseを別々に記載しており、ツールのコード利用条件とモデル重みの条件を混同しないよう注意が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 対象記事（公開日確認）: https://make-profit.net/2026/11/19/genai-lab-107-phosphene-mac-app-minimax-h3-ltx-2-5-mlx-apple-silicon-m1-m5-from-16gb-h3-draft-standard-16gb-high-18gb-user-median-5s-ltx-m4-16gb-10m40s-m4-max-64gb-3m-h3-licence-excludes-eu-uk-korea-u/
Phosphene公式H3資料: https://phosphene.video/ja/models/hailuo-h3/
MiniMax H3重みのLICENSE（OpenVDN配布ページ）: https://huggingface.co/OpenVDN/vdn-minimax-h3-edge/blob/main/LICENSE
FreeVideo公式README: https://github.com/FlashML-org/FreeVideo

## 変更履歴

- 2026-12-24: 初回登録
