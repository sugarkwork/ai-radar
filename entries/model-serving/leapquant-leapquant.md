---
name: "LeapQuant"
genre: "model-serving"
url: "https://github.com/leapquant/LeapQuant"
repo: "leapquant/LeapQuant"
license: "Apache-2.0"
stars: 70
language: "Python"
created: "2026-11-11"
updated: "2026-11-16"
forks: 7
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 1370
archived: false
flags: ["unverified"]
risk_notes: "速度・精度の数値はREADME記載の結果で、独立に確認していない。手順の実用性・再現性も未確認。"
type: "repo"
added: "2026-12-08"
first_seen: "2026-12-08"
sources: ["https://x.com/NFT_Chen/status/2120940182178599040"]
fetched_at: "2026-12-08T06:41:13.210012+00:00"
---

# LeapQuant

## 出来ること

- 公式READMEによると、LeapQuantはQwen系・Kimi系・GLM系の線形注意機構モデルについて、recurrent stateを量子化する手法・実装。per-window quantization、Compensator Tokens、residual smoothingの3手法を説明し、vLLMプラグインとして利用する手順を掲載している。速度・精度の数値はREADMEの報告。

## 目的・背景

- READMEは、線形注意機構では各デコード時に固定サイズのrecurrent stateを読み書きする処理が推論のボトルネックになると説明する。量子化誤差の蓄積やstate内の外れ値に対処するため、stateの量子化頻度を窓単位にし、外れ値を高精度で保持し、残差を平滑化する方法を紹介している。

## 依存関係

- READMEはLeapQuantがvLLM、TileLang、Flash Linear Attentionを基盤にしていると記載。

## 実行条件

- READMEではvLLM 0.30.0へのプラグイン統合と、Qwen（Gated DeltaNet）およびGLM（Kimi Delta Attention）モデルのサポートを記載。性能結果の測定GPUとしてNVIDIA B200、RTX PRO 6000、RTX 5090を挙げている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：
```bash
git clone https://github.com/leapquant/LeapQuant.git
cd LeapQuant && pip install -e .
bash serve.sh <model>
```
`serve.sh`は8-bit recurrent stateを使うOpenAI互換のvLLMサーバーを起動し、追加引数は`vllm serve`に渡すと説明されている。

## 変更履歴

- 2026-12-08: 初回登録
