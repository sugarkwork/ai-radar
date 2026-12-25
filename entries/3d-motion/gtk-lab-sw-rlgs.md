---
name: "RLGS: Gaussian Splatting向け適応型ハイパーパラメータ調整"
genre: "3d-motion"
url: "https://github.com/GTK-LAB-SW/RLGS"
repo: "GTK-LAB-SW/RLGS"
license: "MIT"
stars: 5
language: "Python"
created: "2026-12-07"
updated: "2026-12-21"
forks: 2
open_issues: 0
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 7
size_kb: 13497
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、全手法で新規環境への依存関係導入を含む一連の検証は未完了です。また、リポジトリAPIのMIT表示に対し、READMEは実装ごとに適用ライセンスが異なり、上流コード・素材・依存関係は各自の条件に従うとしています。利用前に各実装のライセンスと同梱通知を確認してください。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2133260881521938645"]
fetched_at: "2026-12-25T20:07:47.022245+00:00"
---

# RLGS: Gaussian Splatting向け適応型ハイパーパラメータ調整

## 出来ること

- Gaussian Splattingの再構成中にハイパーパラメータを調整する研究実装です。READMEでは、RLLRが学習率を、RLDSが対応バックボーンのデンシフィケーション関連ハイパーパラメータを適応させると説明されています。Taming-3DGS、AsymGS-EMA、3DGS-MCMC、LichtFeld Studio向けなどの実装があります。

## 目的・背景

- READMEの説明では、短いシミュレーション学習で候補設定を評価し、再構成報酬を使って後続の設定更新を導く方式です。

## 依存関係

- Python実装は方式ごとに別環境で、PyTorch、CUDA、ラスタライザの依存関係も異なります。RL-LichtFeldはC++およびCUDAのネイティブビルドを使用します。

## 実行条件

- 実装ごとにセットアップ手順が異なります。RL-LichtFeldの再現手順はLinuxでネイティブビルド前提条件を導入して実行するよう記載されています。READMEは互換環境でのCUDAスモークテストとチェックポイント評価を報告していますが、全手法について新規環境への依存関係導入から通しで検証したわけではないとしています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 利用するバックボーンに対応する実装ディレクトリのREADMEとSETUP_AND_TEST.mdを確認し、その方式のセットアップ手順に従います。RL-LichtFeldではREADME記載の例として `bash rl_lichtfeld/reproduce_tnt.sh` を実行できます。

## 変更履歴

- 2026-12-25: 初回登録
