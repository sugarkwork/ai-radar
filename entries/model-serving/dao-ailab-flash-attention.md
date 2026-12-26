---
name: "FlashAttention"
genre: "model-serving"
url: "https://github.com/Dao-AILab/flash-attention"
flags: ["unverified"]
risk_notes: "投稿にある「同じ計算で待ち時間が大幅に減る」という説明や、他方式との速度・費用比較は、提示されたREADMEだけでは確認できない。"
repo: "Dao-AILab/flash-attention"
stars: 25479
forks: 3340
open_issues: 1525
size_kb: 24967
language: "Python"
created: "2022-05-19"
updated: "2026-12-23"
archived: false
license: "BSD-3-Clause"
commits_30d: 38
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/danikkk_wqs/status/2136856962134331833"]
fetched_at: "2026-12-26T19:14:54.466736+00:00"
---

# FlashAttention

## 出来ること

- FlashAttentionおよびFlashAttention-2の公式実装を提供する。READMEにはFlashAttention-3のベータ版とFlashAttention-4についても記載がある。

## 目的・背景

- READMEはFlashAttentionを「Fast and Memory-Efficient Exact Attention with IO-Awareness」と説明し、FlashAttention-2については並列処理と作業分割を扱う論文を案内している。投稿の速度・費用比較はREADMEから独立には確認できない。

## 依存関係

- README記載の一般要件はCUDAまたはROCm toolkit、PyTorch 2.2以上、Pythonパッケージのpackaging、psutil、ninja。CUDA版はCUDA 12.0以上、ROCm版はROCm 6.0以上。

## 実行条件

- READMEではLinuxを要件としている。Windowsはv2.3.2以降で動作報告があるものの、コンパイルの追加テストが必要と記載。CUDA版FlashAttention-2はAmpere、Ada、Hopper GPUに対応するとされる。FlashAttention-3ベータ版はH100/H800とCUDA 12.3以上が要件。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 一般版は `pip install flash-attn --no-build-isolation`。CUDA向けFlashAttention-3ベータ版はREADMEの手順に従い `cd hopper` の後 `python setup.py install`。

## 変更履歴

- 2026-12-26: 初回登録
