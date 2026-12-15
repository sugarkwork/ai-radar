---
name: "Coarse-to-Sparse Diffusion for Efficient Image and Video Generation"
genre: "article"
url: "https://arxiv.org/abs/2612.10446"
published: "2026-12-07"
flags: ["unverified"]
risk_notes: "速度向上と品質維持は論文著者らの報告値であり、この候補の確認では独立した再現実験を行っていない。適用可能なモデルや実用上の再現性は個別に確認が必要。"
type: "article"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/studio_yebisu/status/2132638732948025586"]
fetched_at: "2026-12-15T11:40:05.698998+00:00"
---

# Coarse-to-Sparse Diffusion for Efficient Image and Video Generation

## テーマ

- Coarse-to-Sparse (C2S) Diffusionは、拡散モデルのデノイズ過程で解像度を段階的に上げ、アテンションを局所化して計算量を減らす手法。論文は、モデルのパワースペクトルから時空間の粗解像度・疎アテンションのスケジュールを決めるとしている。

## 著者の主張

- 著者らは、事前学習済みモデルへ追加学習なしで適用した場合、画像で最大12.8倍、動画で最大7.6倍高速化し、few-step蒸留と組み合わせた場合は最大86.6倍で、ベースモデルの1回のデノイズ処理より短い計算で生成できると報告している。これらは論文中の著者らの実験報告であり、独立実測ではない。

## 裏取り・注意点

- arXivの書誌情報と要旨で論文名、著者、提出日、C2Sの概要、速度向上の数値を確認。論文は手法の仕組みを説明する技術資料として利用できるが、具体的な適用手順の再現性や、他のモデル・環境で同じ速度と品質が得られるかはこの確認では検証していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Howard Xiao, Weiwei Wu, Gordon Wetzstein, “Coarse-to-Sparse Diffusion for Efficient Image and Video Generation,” arXiv:2612.10446, https://arxiv.org/abs/2612.10446

## 変更履歴

- 2026-12-15: 初回登録
