---
name: "LiteCa: Memory-Efficient Feature Caching for Diffusion Acceleration"
genre: "article"
url: "https://arxiv.org/abs/2612.06318"
published: "2026-12-03"
flags: ["unverified"]
risk_notes: "キャッシュメモリ90〜99%削減や生成品質・推論速度の改善は論文著者らの実験報告であり、ここでは独立に再現・検証していない。論文は手法と実験設定を示すが、対象実装の実用環境での動作や再現性は未確認。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/crazyMLguy/status/2135487366995611751"]
fetched_at: "2026-12-22T23:53:50.846973+00:00"
---

# LiteCa: Memory-Efficient Feature Caching for Diffusion Acceleration

## テーマ

- Diffusion Transformer（DiT）の特徴キャッシュにおけるメモリ負荷を抑えるLiteCaの手法を扱う論文。AdaLN変調パラメータの低ランク構造を利用し、残差キャッシュと少数の集約特徴キャッシュでモジュール単位のキャッシュを近似する設計を説明している。

## 著者の主張

- 著者らはLiteCaを学習不要の方式とし、キャッシュのランクをメモリ予算に合わせて調整できると述べる。またTest-Time Correctionを導入し、評価したDiTモデルでモジュール単位キャッシュに比べ特徴キャッシュメモリを90〜99%削減しつつ、推論速度と生成品質を改善したと報告している。これらは論文中の著者らによる主張・実験結果。

## 裏取り・注意点

- 論文本文には、低ランク集約キャッシュの構成、Test-Time Correction、評価設定と結果が記載されている。公式GitHub READMEにはインストールとFLUX.1-devの実行例もあるが、登録対象は論文記事。論文の性能値や手法の実用性を独立には再現していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文本文・要旨・提出日: https://arxiv.org/html/2612.06318
公式リポジトリREADME（実行例との照合）: https://github.com/samynhn/LiteCa

## 変更履歴

- 2026-12-23: 初回登録
