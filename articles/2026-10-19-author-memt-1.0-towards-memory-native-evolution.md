---
name: "MemT-1.0: Towards Memory-Native Evolution"
genre: "article"
url: "https://arxiv.org/abs/2610.26825"
published: "2026-10-19"
flags: ["unverified"]
risk_notes: "性能値やベンチマーク結果は論文著者による報告で、今回、独立した再現・実機評価は確認していない。論文のCode欄は公式リポジトリにリンクするが、ソフトウェアの利用条件は論文と異なる。"
type: "article"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/MemOS_dev/status/2124623963087126562"]
fetched_at: "2026-12-04T11:27:22.197072+00:00"
---

# MemT-1.0: Towards Memory-Native Evolution

## テーマ

- 基盤モデルの計算にメモリを組み込み、情報を継続的に蓄積・利用する「memory-native」方式のMemT-1.0を提案する論文。

## 著者の主張

- 論文では、Gated DeltaNet-2によるターン内のメモリ更新、Mixture-of-Storage、34Bトークンのデータを用いた2段階学習を説明し、MemT-1.0-NanoとMemT-1.0-Flashを評価したと報告している。著者らは、評価したパラメトリック・メモリのベースラインを平均で上回り、検索拡張方式に対して競争力を保ったと主張する。また、128Kトークンの履歴でNanoが全履歴KVキャッシュに対して約1.86倍のエンドツーエンド推論速度、永続ストレージを66分の1にしたと報告している。これらは論文内の著者報告である。

## 裏取り・注意点

- 論文のCode欄は公式リポジトリ https://github.com/MemTensor/MemT-1.0 を案内している。リポジトリREADMEによると、推論例はLinux、NVIDIA CUDA、Python 3.11以降を前提とし、Nanoの起動例は2 GPUを使用する。READMEではリポジトリソフトウェアをPolyForm Noncommercial License 1.0.0、論文資料をCC BY-NC-SA 4.0として別扱いにしており、モデル重み等の条件も別途確認が必要。これらは論文自体の内容ではなく、リンク先の公式配布元で確認した情報。性能結果の独立再現は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文本文・公開日: https://arxiv.org/abs/2610.26825 — https://arxiv.org/pdf/2610.26825
公式リポジトリREADME: https://github.com/MemTensor/MemT-1.0

## 変更履歴

- 2026-12-04: 初回登録
