---
name: "Aurora2-400M-A20M-QAT"
genre: "model-serving"
url: "https://huggingface.co/AuroraAI-Research/Aurora2-400M-A20M-QAT"
model: "AuroraAI-Research/Aurora2-400M-A20M-QAT"
license: "apache-2.0"
downloads: 342
likes: 11
created: "2026-11-22"
updated: "2026-11-22"
flags: ["unverified"]
risk_notes: "品質評価値と学習・圧縮の説明は配布者による報告で、独立検証は未確認。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/mapte_fireball/status/2124748895007949125"]
fetched_at: "2026-12-27T08:57:23Z"
---

# Aurora2-400M-A20M-QAT

## 出来ること

- 配布者の説明では、Aurora2-400M-A20MをLittleBit-2で量子化し、元モデルを教師とする知識蒸留で品質回復を試みたモデル。専門家部分は約0.5 bit/weight、注意機構と共有専門家は約4 bit/weight、埋め込みとn-gram表はINT4で保存される。

## 目的・背景

- 疎Mixture-of-Expertsモデルの極低ビット量子化、量子化ノイズ下のルーティング、小規模言語モデルの研究向けとして公開されている。モデルカード掲載の評価ではベースモデルよりベンチマークスコアが低く、指示調整済みのアシスタントではない。

## 収録ファイル

- 配布リポジトリにはパック済み重みが含まれ、密なFP32・BF16・FP16版は含まれない。二値因子は符号を1 byteに8個格納し、LittleBitのスケールはFP16。

## 実行条件

- Transformersで使う場合、独自アーキテクチャのため`trust_remote_code=True`が必要。モデルカードはローダーが符号をFP32テンソルに展開し、各forwardで量子化層の重みを再構築すると説明している。したがって27.5 MBは保存・ダウンロード時のサイズであり、専用binary-matmulカーネルなしではメモリや速度の改善を意味しない。バッチサイズ1またはパディングなしを推奨し、beam searchは非対応。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例では、`AutoTokenizer.from_pretrained(repo, trust_remote_code=True)`と`AutoModelForCausalLM.from_pretrained(repo, trust_remote_code=True)`で読み込み、`model.generate(...)`でテキストを生成する。例の実行自体は確認していない。

## 変更履歴

- 2026-12-27: 初回登録
