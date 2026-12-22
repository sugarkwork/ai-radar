---
name: "PhysDock: a physics-guided all-atom diffusion model for protein-ligand complex prediction"
genre: "article"
url: "https://www.nature.com/articles/s41467-026-80211-6"
published: "2026-12-10"
flags: ["unverified"]
risk_notes: "redocking・cross-docking・virtual screening の性能は論文著者らの報告であり、独立検証済みの実績としては扱わない。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/peter_xie3/status/2135022883281801671"]
fetched_at: "2026-12-21T16:28:42.735289+00:00"
---

# PhysDock: a physics-guided all-atom diffusion model for protein-ligand complex prediction

## テーマ

- PhysDock によるタンパク質–リガンド複合体構造予測。

## 著者の主張

- 論文は、リガンドの柔軟性と結合ポケット側の構造調整を全原子拡散でモデル化し、物理事前情報を条件付けに用いるほか、denoising 中に二段階の物理ガイダンスを行う手法を提示する。著者らは redocking benchmark での高い性能、cross-docking で先行モデルを15%上回る性能、カンナビノイド受容体選択性の予測や TrkC kinase の virtual screening 例を報告している。これらは論文中の著者報告である。

## 裏取り・注意点

- Nature Communications の一次記事でタイトル、要旨、公開日を確認。論文要旨によれば入力はタンパク質構造とリガンドで、出力は複合体構造予測。性能や応用例は著者らの benchmark・解析結果であり、独立した再現性確認を意味しない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Nature Communications 論文: https://www.nature.com/articles/s41467-026-80211-6

## 変更履歴

- 2026-12-22: 初回登録
