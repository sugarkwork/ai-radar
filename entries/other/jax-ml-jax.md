---
name: "JAX"
genre: "other"
url: "https://github.com/jax-ml/jax"
repo: "jax-ml/jax"
license: "Apache-2.0"
stars: 36822
language: "Python"
created: "2018-10-25"
updated: "2026-12-23"
forks: 4016
open_issues: 2696
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 212079
archived: false
flags: ["unverified"]
risk_notes: "READMEはJAXを金融市場予測ツールとして説明していない。投稿の金融用途に関する記述をJAXの機能として扱わない。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/imryven/status/2135348582983024951"]
fetched_at: "2026-12-23T03:43:55.301952+00:00"
---

# JAX

## 出来ること

- Pythonの数値関数を自動微分できる。`jax.jit`で関数をXLAコンパイルし、`jax.vmap`で配列軸に沿って関数を適用できる。READMEにはこれらの変換を組み合わせた例がある。

## 目的・背景

- アクセラレータ向け配列計算、プログラム変換、高性能数値計算、大規模機械学習向けのPythonライブラリ。READMEは研究プロジェクトであり、Googleの公式製品ではないと説明している。

## 依存関係

- READMEはXLAをコンパイルとアクセラレータへのスケーリングに使用すると説明している。その他の依存関係は、添付READMEからは確認できない。

## 実行条件

- README記載の対応表では、CPUはLinux x86_64・Linux aarch64・Mac aarch64・Windows x86_64・Windows WSL2 x86_64で対応。GPU等は種類とOSごとに対応状況が異なり、一部はexperimental。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CPUの場合は `pip install -U jax`。READMEの例では `import jax` と `import jax.numpy as jnp` を使い、関数に `jax.grad` を適用して勾配を計算する。実行結果はここでは独立検証していない。

## 変更履歴

- 2026-12-23: 初回登録
