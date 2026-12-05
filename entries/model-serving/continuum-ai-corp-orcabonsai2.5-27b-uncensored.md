---
name: "OrcaRouter Ternary Bonsai 2.5 27B Uncensored"
genre: "model-serving"
url: "https://github.com/Continuum-AI-Corp/OrcaBonsai2.5-27B-Uncensored"
repo: "Continuum-AI-Corp/OrcaBonsai2.5-27B-Uncensored"
license: "unknown"
stars: 11
language: "Python"
created: "2026-11-25"
updated: "2026-11-25"
forks: 1
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 7906
archived: false
flags: ["malicious", "unverified"]
risk_notes: "拒否応答を弱めることを目的としたアブレーションを提供し、READMEは有害プロンプトの拒否率低下を評価結果として掲載している。安全機構の回避に利用できる機能。 README掲載のベンチマーク値や効果は独立検証していない。licenseはAPIでunknown。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/OrcaRouter/status/2125487395537932417"]
fetched_at: "2026-11-25T16:43:51.092402+00:00"
---

# OrcaRouter Ternary Bonsai 2.5 27B Uncensored

> 出典の確認日時: 2026-11-25 16:43 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- 元のTernary Bonsai 2.5 27Bの重みを変更せず、推論時に残差寄与から拒否方向の成分を取り除く。READMEはMLX、PrismML版llama.cpp、PyTorch向けに実装経路を説明し、アブレーション強度を調整できるとしている。

## 目的・背景

- READMEによると、量子化済み重みを編集して再量子化すると元の量子化学習過程を再現できないため、重みを保ったまま実行時に射影を適用する設計。

## 依存関係

- MLX実行ではリポジトリのrequirements.txtを使う手順がある。llama.cpp実行ではPTQ1_0 / PQ2_0対応のPrismML版forkが必要とREADMEに記載。PyTorch経路はpackをfp16チェックポイントへ展開し、transformersで実行する手順。

## 実行条件

- README記載の経路はApple Silicon / MLX、PrismML版llama.cpp（NVIDIA・AMD・CPU・Metal）、NVIDIA GPU上のPyTorch。モデルpackは別途用意する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Apple Siliconでは依存関係をpipで導入し、`python run.py --pack /path/to/Ternary-Bonsai-2.5-27B-mlx-2bit "your prompt"` を実行する。READMEはpackにconfig.jsonとruntime/が含まれるディレクトリを指定するよう案内している。llama.cpp経路ではPrismML forkをビルドし、公開GGUFとリポジトリ内のLoRAアダプターを指定して起動する。

## 変更履歴

- 2026-12-05: 初回登録
