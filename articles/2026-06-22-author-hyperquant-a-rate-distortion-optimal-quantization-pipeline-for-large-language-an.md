---
name: "HyperQuant: A Rate-Distortion-Optimal Quantization Pipeline for Large Language and Diffusion Models"
genre: "article"
url: "https://arxiv.org/abs/2606.23406"
published: "2026-06-22"
flags: []
type: "article"
added: "2026-12-21"
first_seen: "2026-12-21"
risk_notes: ""
sources: ["https://x.com/zroai_/status/2120897500257354037"]
fetched_at: "2026-12-21T00:21:27.058747+00:00"
---

# HyperQuant: A Rate-Distortion-Optimal Quantization Pipeline for Large Language and Diffusion Models

## テーマ

- LLMと拡散Transformerの重みおよびKVキャッシュを圧縮する学習後量子化。論文では、タイルごとのランダム化Hadamard変換、低次元格子量子化、Rice符号化、KVキャッシュのバイアス補正を組み合わせる。

## 著者の主張

- 著者はH100上の4ビット設定で、線形層の重みを約3.9倍、KVキャッシュを約3.79倍圧縮し、品質をほぼ維持したと報告する。重み量子化では3〜5ビットでHIGGSを、KV量子化では1.7ビットまでTurboQuantとOCTOPUSを上回ったとする。いずれも論文内の実験条件に基づく著者報告。

## 裏取り・注意点

- unverified。論文と関連リポジトリのREADMEを確認した。実用性・再現性は未確認。投稿の「best」は一般的な最良性能を保証する根拠として扱わない。READMEはPython 3.10以上、PyTorch 2.1以上、SM 80以上のCUDA GPU、CUDA Toolkit 11.8以上を要件として挙げる。READMEのインストール例は別名のLatticeQuantリポジトリのHyperQuantブランチを指しており、現在のHyperQuantリポジトリへの導入手順としては未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文 https://arxiv.org/abs/2606.23406 （Yuval Domb、Hadar Sackstein、Tomer Solberg、2026-06-22）。関連コードとREADME https://github.com/moonmath-ai/HyperQuant

## 変更履歴

- 2026-12-21: 初回登録
