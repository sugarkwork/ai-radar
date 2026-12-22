---
name: "Tessera: Unlocking Heterogeneous GPUs through Kernel-Granularity Disaggregation"
genre: "article"
url: "https://arxiv.org/abs/2604.10180"
published: "2026-04-11"
flags: ["unverified"]
risk_notes: "最大2.3倍のスループット向上、最大1.6倍のコスト効率向上などは論文著者による評価結果の主張。独立検証や実用環境での再現性は未確認。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/arnaudmercier/status/2135055390601560258"]
fetched_at: "2026-12-21T17:31:06.344517+00:00"
---

# Tessera: Unlocking Heterogeneous GPUs through Kernel-Granularity Disaggregation

## テーマ

- 異なる種類のGPUを組み合わせた大規模モデル推論で、処理をGPUごとに分ける際の粒度をモデル単位などから個々のカーネル単位に細分化する Tessera を紹介する研究論文。

## 著者の主張

- 著者らは、PTXからカーネル間依存関係を抽出し、通信と計算をパイプラインで重ね、ワークロードを考慮したスケジューリングと実行時の適応を行う設計を提示している。論文の要旨では、異種GPU 5種類、モデル構造4種類、最大16 GPUで評価し、既存の分割方式に対してスループット最大2.3倍、コスト効率最大1.6倍と報告している。これらは著者らの評価結果であり、独立実測ではない。

## 裏取り・注意点

- arXivの論文ページで題名、著者、公開履歴と要旨を確認。投稿初版は2026-04-11、確認時点の版はv4（2026-12-18改訂）。要旨の評価値は著者らの報告であり、ここでは実用環境での再現性や独立検証を確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2604.10180

## 変更履歴

- 2026-12-22: 初回登録
