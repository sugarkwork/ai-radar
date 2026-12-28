---
name: "ergo-exl3"
genre: "model-serving"
url: "https://github.com/HawkBearPig/ergo-exl3"
repo: "HawkBearPig/ergo-exl3"
license: "Apache-2.0"
stars: 6
language: "Python"
created: "2026-12-08"
updated: "2026-12-09"
forks: 1
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 95
archived: false
flags: ["unverified"]
risk_notes: "ビルド時間・費用・KL divergence・再ビルド一致・推論速度などはREADME著者の報告で、ここでは独立検証していない。提示されたREADME本文は「Designing the 3.08 bpw recipe」途中までのため、後続の手順や制約は確認できていない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ai_hakase_/status/2130936462795219403"]
fetched_at: "2026-12-28T03:56:16.205281+00:00"
---

# ergo-exl3

## 出来ること

- READMEでは、Amazon Ergo BF16チェックポイントをEXL3へ量子化するためのカスタムドライバー、3.08 bpwのレシピ、評価方法、B300上でのビルド手順を説明している。著者は量子化済みチェックポイントを4台のDGX Sparkで動かしたと報告している。

## 目的・背景

- READMEによると、元のBF16チェックポイントは2.2 TBで、著者は4台のDGX Sparkのメモリに収めるため、単一のNVIDIA B300を使って435 GBのEXL3チェックポイントを作成した。レシピ設計では層ごとの感度を調べ、行列ごとに量子化ビット幅を調整したと説明している。

## 依存関係

- READMEに記載された構成では、`transformers`からErgoの層を実行し、`exllamav3`の量子化ライブラリに行列と収集したHessianを渡す。推論側の例として`dgpp`を挙げている。README本文に記載のない追加依存関係は不明。

## 実行条件

- READMEが示すビルド環境は、NVIDIA B300（268 GiB VRAM）、ホストRAM 503 GB、コンテナディスク4 TB。著者は元チェックポイントのステージングに2.2 TBが必要とし、別の小さいGPU構成は未テストと記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEでは、Runpod上のB300ポッドにBF16チェックポイントを配置し、`ergoq.py`で層ごとの量子化を進める手順を説明している。提示された本文には、実行コマンドを含む完全な再現手順は含まれていない。

## 変更履歴

- 2026-12-28: 初回登録
