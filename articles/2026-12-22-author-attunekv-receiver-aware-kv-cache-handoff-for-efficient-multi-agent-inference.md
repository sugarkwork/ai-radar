---
name: "AttuneKV: Receiver-Aware KV-Cache Handoff for Efficient Multi-Agent Inference"
genre: "article"
url: "https://arxiv.org/abs/2612.37607"
published: "2026-12-22"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/arnaudmercier/status/2135706627437187270"]
fetched_at: "2026-12-23T12:28:57.159187+00:00"
---

# AttuneKV: Receiver-Aware KV-Cache Handoff for Efficient Multi-Agent Inference

## テーマ

- 複数の LLM エージェント間で KV キャッシュを引き継ぐ際、受信側で再計算する位置と保持する位置を選び、初回トークン生成までの時間（TTFT）とキャッシュ使用量を抑える手法。

## 著者の主張

- 受信側の最初のトークンを処理し、その層別アテンションで再計算位置を選ぶ。各 KV エントリの除去によるアテンション出力の変化を保持位置の選択に使う。著者は入力 12,288 トークンで dense prefill 比 2.92 倍の TTFT 高速化、メッセージ KV 量 1.50 GiB から 0.75 GiB への削減を報告している。約 10K トークンの評価では正答率 76.95% と dense prefill の 77.10% を報告している。

## 裏取り・注意点

- unverified。数値は著者の報告であり、実用性と再現性は未確認。論文からリンクされたリポジトリの README に実験手順を確認した。README は Llama-3.1-8B-Instruct と Qwen2.5-Coder-7B-Instruct を指定し、Python 3.12、PyTorch、requirements.txt の依存関係を案内している。GSM8K と HumanEval ではモデル生成コードを bubblewrap 内で実行する構成と記載されている。送受信間のモデル共有が前提。コードの実行は行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [arXiv 論文](https://arxiv.org/abs/2612.37607) · [論文からリンクされた実装 README](https://github.com/hungchun0201/attunekv-release#readme)

## 変更履歴

- 2026-12-23: 初回登録
