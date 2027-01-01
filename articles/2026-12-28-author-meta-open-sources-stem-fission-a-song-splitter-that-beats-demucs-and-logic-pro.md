---
name: "Meta Open-Sources Stem Fission, a Song Splitter That Beats Demucs and Logic Pro"
genre: "article"
url: "https://foundermag.co/launches/stem-fission/"
published: "2026-12-28"
flags: ["unverified"]
risk_notes: "評価値や聴取テストの結果は記事および論文の報告で、独立した実機検証ではない。比較対象の一部は異なる試験条件の数値と記事が注記している。記事はSmall版の速度を約40倍と記す一方、公式READMEも同趣旨を示すが、特定環境での速度は未確認。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2138113343852524012"]
fetched_at: "2027-01-01T22:37:58.934549+00:00"
---

# Meta Open-Sources Stem Fission, a Song Splitter That Beats Demucs and Logic Pro

## テーマ

- Metaの音源分離モデルStem Fissionを紹介する技術記事。曲をボーカル、ドラム、ベース、その他の4ステムに分けるモデル構成と、論文に記載された評価結果をまとめている。

## 著者の主張

- 記事は、v1-Large、v1-Small、分離済みボーカル用のdereverb-v1-Largeを紹介し、Small版はLarge版より約40倍速いと記載。MUSDB18-HQの平均cSDRは、各ステムを単独で分離した条件で14.97 dB、4ステム同時条件で14.48 dBとする。著者は、比較対象の一部が異なる評価条件に基づくと注記している。

## 裏取り・注意点

- 公式GitHub READMEで4ステム出力、3モデル、Python 3.11以降、GPU推奨、インストールとCLI・Python利用例を確認。公式READMEはMITライセンス、Small版の約40倍の速度、初回の重み取得についても記載している。arXiv論文の投稿日は2026-12-17で、記事が示すMUSDB18-HQの評価値と一致する。ベンチマーク値および聴取テストは研究チームの報告であり、個々の音源や環境での品質・速度を保証しない。記事自体はインストールから実行までのコマンドを示すが、実機での再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事: https://foundermag.co/launches/stem-fission/
公式README: https://github.com/facebookresearch/stem-fission
論文: https://arxiv.org/abs/2612.27694

## 変更履歴

- 2027-01-01: 初回登録
