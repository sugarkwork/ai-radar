---
name: "frax"
genre: "other"
url: "https://github.com/StanfordASL/frax"
repo: "StanfordASL/frax"
flags: ["unverified"]
risk_notes: "README記載の性能値は作者の説明であり、独立実測ではありません。CPUでの計算時間は約25〜100 kHzなどとされていますが、処理内容やバッチサイズなどに依存します。"
stars: 785
forks: 55
open_issues: 0
size_kb: 58087
language: "Python"
created: "2026-04-05"
updated: "2026-11-21"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/tokufxug/status/2119619035763720645"]
fetched_at: "2026-11-22T16:35:04.562415+00:00"
---

# frax

> 出典の確認日時: 2026-11-22 16:34 UTC ～ 2026-11-22 16:35 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- JAXを用いたロボットの運動学・動力学計算ライブラリです。質量行列、リンクやフレームの変換、ヤコビアン、重力・遠心力・コリオリ力などを扱えます。逆運動学やリターゲティング用のfrax.ik、Manipulator・Humanoid・Quadruped向けの補助機能もREADMEで案内されています。

## 目的・背景

- READMEでは、自動微分を使って運動学・動力学を通した勾配を得られることを、柔軟なコントローラー設計や手作業でのヤコビアン導出を減らす利点として説明しています。性能値は作者の提示で、CPUの典型的なコントローラーで約25〜100 kHz、GPU・TPUでバッチサイズに応じて毎秒1億超の計算を挙げています。これらは独立実測値ではありません。

## 依存関係

- Python製で、JAXを利用します。逆運動学を含む導入例は `pip install "frax[ik]"`。ソースから導入する場合は `pip install -e ".[ik]"` と記載されています。GPU・TPU向けには `[cuda12]`、`[cuda13]`、`[tpu]` のタグも案内されています。

## 実行条件

- JAXの処理は、最上位の関数呼び出しを `jax.jit` で包むと性能を得やすいとREADMEは案内しています。CPUで動かす場合は `JAX_PLATFORMS=cpu` などでCPUを指定できます。CPUで動かす一般的な用途向けにJAX/XLAを単一スレッドにする設定例もあります。衝突計算には球形化した衝突モデルが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install "frax[ik]"` で導入します。
2. Pythonで `import frax` と `import jax` を行い、`robot = frax.Robot("path/to/your/robot.urdf")` でロボットを読み込みます。
3. `q = robot.default_configuration` を取得し、`robot.mass_matrix(q)` で質量行列を計算します。
4. 性能が必要な処理は、READMEの例のように関数を `@jax.jit` で包みます。

## 変更履歴

- 2026-12-05: 初回登録
