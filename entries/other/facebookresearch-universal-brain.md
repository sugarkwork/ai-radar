---
name: "Universal Brain Model"
genre: "other"
url: "https://github.com/facebookresearch/universal-brain"
flags: ["unverified"]
risk_notes: "公開チェックポイントv0.1は事前学習研究の一部を使用。READMEのベンチマーク順位や効果が公開重みでも再現するかは未確認。実用・再現性は未検証（unverified）。コードはMIT、重みはCC BY-NC 4.0とREADMEに記載。"
repo: "facebookresearch/universal-brain"
stars: 1786
forks: 261
open_issues: 40
size_kb: 892
language: "Jupyter Notebook"
created: "2026-12-09"
updated: "2026-12-15"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RoundtableSpace/status/2134563202209874423"]
fetched_at: "2026-12-21T06:58:20.049120+00:00"
---

# Universal Brain Model

## 出来ること

- READMEによると、EEG、MEG、iEEG、fMRI、fNIRSを各入力層で処理し、埋め込みを取得できる。公開エンコーダーは1.6M〜85Mパラメータ。入力射影込みでは46M〜130M。

## 目的・背景

- 著者は11.3万時間の記録を用い、信号のマスク部分の復元と刺激の予測で事前学習したと説明。NeuralBenchの74タスク・60モデルの比較で各計測方式の首位と報告している。独立実測は未確認。

## 依存関係

- Python 3.12以降、PyTorch。インストール時にneuroai 0.5.0が導入される。READMEの実行例はMNEを使用。重みは初回利用時にHugging Face Hubから取得されると記載。

## 実行条件

- READMEではTinyを使うチュートリアルはCPUで数分と説明。入力形式は計測方式ごとに異なる。コードはMIT、重みはCC BY-NC 4.0。GPU要件と必要メモリは取得範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Python 3.12以降で `pip install universal-brain` を実行。
2. READMEのEmbed brain recordingsに従い、MNEのサンプルデータと `load_processor("base", device="eeg")`、`load_encoder("base", device="eeg")` を使用。
3. `processor(path, starts=[0, 8, 16], duration=8)` で入力を作り、`torch.no_grad()` 内で `tokens = encoder(**inputs)` を取得。
4. `tokens.mean(dim=1)` で窓ごとのベクトルを得る。

## 変更履歴

- 2026-12-22: 初回登録
