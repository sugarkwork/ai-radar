---
name: "Extracting Neural Materials from Images"
genre: "article"
url: "https://nvlabs.github.io/neumatex/"
published: "2026-06-25"
flags: ["unverified"]
risk_notes: "手順と効果は著者らの説明・実験報告に基づく。読者環境での実用性や再現性は未確認。"
type: "article"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/tokufxug/status/2137724802463125928"]
fetched_at: "2026-12-29T03:44:11.942064+00:00"
---

# Extracting Neural Materials from Images

## テーマ

- 複数視点画像から、PBRより複雑な反射・散乱表現を持つニューラルマテリアルを復元する NeuMatEx の研究解説。

## 著者の主張

- 著者らは、Lambertian diffuse成分とニューラルspecular成分を用いて、haze、dust、clearcoat、fuzz、scatteringなどを含む材質を表現できると説明している。手法は、複数視点画像とメッシュからLarge Material Reconstruction Model (LMRM) が初期材質と不確実性を予測し、その後、不確実性に応じた正則化を用いて微分可能な逆パストレーシングでtriplaneを最適化する二段階構成。著者らは合成・実物アセットでの比較実験と、リアルタイムパストレーシング対応を報告している。

## 裏取り・注意点

- 記載した構成・手順・比較結果は記事および著者らの論文に基づく。独立した実装確認や再現性の検証は行っていない。記事の実験結果は著者らの報告として扱う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- NVIDIAのNeuMatEx研究ページと、同ページからリンクされたarXiv論文。

## 変更履歴

- 2026-12-29: 初回登録
