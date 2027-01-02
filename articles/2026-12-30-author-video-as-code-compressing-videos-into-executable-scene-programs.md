---
name: "Video-as-Code: Compressing Videos into Executable Scene Programs"
genre: "article"
url: "https://arxiv.org/abs/2612.49045"
published: "2026-12-30"
flags: ["unverified"]
risk_notes: "比較結果は論文記載の実験条件（UVG・HEVC-Bの各シーケンス先頭96フレーム、1920×1080、指定された評価指標と比較手法）に基づく。一般の動画や別条件で同じ結果になるかは確認されていない。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/rS_alonewolf/status/2138878135433310517"]
fetched_at: "2027-01-02T02:27:14.933922+00:00"
---

# Video-as-Code: Compressing Videos into Executable Scene Programs

## テーマ

- 動画フレームを直接保存する代わりに、元のカメラ軌跡に沿って映像を再構成する動的3Dシーンプログラムとデータを符号化する動画圧縮手法、Video-as-Code（VaC）。

## 著者の主張

- 論文は、コーディングエージェントがシーン構造を作成・修正し、勾配ベースの最適化で連続パラメータを調整する二段階の最適化を提案する。圧縮表現には形状、動き、テクスチャ等を含み、細部の再現には動画全体で共有するニューラルシェーダーとコンパクトなニューラルテクスチャを使う。論文の評価では、UVGとHEVC-Bの0.010〜0.015 bppで、評価対象中の平均LPIPS・DISTS・FIDが最良となり、GLC-Video、GVC-RT、YODAよりPSNRが3.48〜4.14 dB高かったと報告している。

## 裏取り・注意点

- 論文本文では、実験に両データセットのシーケンス先頭96フレーム（1920×1080）を使い、コーディングエージェントにGPT-6.3 Astra in Codexを使用したと記載。PSNRはDCVC-RTより低くなる場合があるとも説明されている。数値は論文著者によるベンチマーク報告であり、独立実測や一般条件での再現を示すものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文「Video-as-Code: Compressing Videos into Executable Scene Programs」 https://arxiv.org/abs/2612.49045

## 変更履歴

- 2027-01-02: 初回登録
