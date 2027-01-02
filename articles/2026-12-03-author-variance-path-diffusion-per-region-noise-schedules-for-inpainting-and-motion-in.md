---
name: "Variance Path Diffusion: Per-Region Noise Schedules for Inpainting and Motion In-Betweening"
genre: "article"
url: "https://arxiv.org/abs/2612.06453"
published: "2026-12-03"
flags: ["unverified"]
risk_notes: "arXiv上で査読中と記載。実装コードの公開状況や、第三者による再現・独立検証はこの資料から確認できない。性能結果は著者らの報告。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2130059785852920007"]
fetched_at: "2027-01-02T06:49:42.311643+00:00"
---

# Variance Path Diffusion: Per-Region Noise Schedules for Inpainting and Motion In-Betweening

## テーマ

- Variance Path Diffusion（VPD）。拡散モデルの累積ノイズ分散を確率過程として扱い、画像の領域やモーションの時間区間ごとに異なるノイズ配分を設計する研究。

## 著者の主張

- 論文では、累積ノイズを期待値が標準スケジュールに沿うGamma過程としてモデル化し、サンプリング時の配分パラメータγにより、生成・編集・インペインティングを一つの学習済みモデルで扱う構成を示す。著者らは、HumanML3Dのモーション補間で全関節キーフレーム誤差が最小または同率最小となり、FFHQ、LSUN Bedroom、ImageNetのインペインティングで新たな最高性能を達成したと報告している。これらは論文内の評価結果に関する著者の主張。

## 裏取り・注意点

- arXivの掲載情報で論文名、著者、投稿日（2026-12-03）を確認。arXivページには「Under Review」とある。論文要旨にはVPDの構成、時間変化するレート（TVR）による低ノイズ領域の問題への対処、および著者らの評価結果が記載されている。実装コードや第三者による再現・独立測定は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2612.06453

## 変更履歴

- 2027-01-02: 初回登録
