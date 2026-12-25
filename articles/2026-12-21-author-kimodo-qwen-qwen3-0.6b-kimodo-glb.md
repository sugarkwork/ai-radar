---
name: "Kimodo Qwen：Qwen3-0.6BでKimodoのテキストエンコーダを置き換え、GLBキャラクターへモーションを適用する手順"
genre: "3d-motion"
url: "https://vfx-desk.com/articles/kimodo-qwen-adapter"
published: "2026-12-21"
flags: ["unverified"]
risk_notes: "VRAMおよび一致度の数値は記事と作者のREADMEに記載された作者側の計測値で、独立実測ではない。記事はインストールや生成物の再生を実行していないと明記している。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/VFXDESK/status/2136329573746786745"]
fetched_at: "2026-12-25T13:50:47.606909+00:00"
---

# Kimodo Qwen：Qwen3-0.6BでKimodoのテキストエンコーダを置き換え、GLBキャラクターへモーションを適用する手順

## テーマ

- NVIDIA KimodoのテキストエンコーダをQwen3-Embedding-0.6Bとアダプタに置き換え、文章から生成した人型モーションをリグ付きGLBへ適用する方法。記事には `kimodo_glb.py animate` の実行例、骨の自動対応と `--bone-map`、モーションを一度生成して複数キャラクターへ適用する `generate` / `bake` の手順がある。

## 著者の主張

- 記事は、作者計測として標準精度でVRAM約17.2GBから2.43GBへの削減、64件の指示文での評価値、リターゲット対応例を紹介している。これらは記事および配布者の説明にある主張であり、独立した実測として扱わない。

## 裏取り・注意点

- 記事そのものに具体的なコマンド例と操作手順が掲載されているため、ナレッジ記事として登録。配布者のGitHub READMEにもGLBのアニメーション出力、骨マップ、生成済みモーションの再利用手順とApache-2.0の記載がある（[公式README](https://github.com/ubaada/kimodo-qwen-adapter)）。記事は実機でのインストール・生成・再生を未確認としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [記事（2026-12-21公開）](https://vfx-desk.com/articles/kimodo-qwen-adapter)／[配布者のGitHub README](https://github.com/ubaada/kimodo-qwen-adapter)／[配布者のHugging Faceモデルカード](https://huggingface.co/ubaada/kimodo-qwen3-0.6b-adapter)

## 変更履歴

- 2026-12-25: 初回登録
