---
name: "Hunyuan-GameCraft"
genre: "video-gen"
url: "https://github.com/Tencent-Hunyuan/Hunyuan-GameCraft-1.0"
repo: "Tencent-Hunyuan/Hunyuan-GameCraft-1.0"
license: "unknown"
stars: 767
language: "Python"
created: "2025-08-13"
updated: "2025-11-28"
forks: 78
open_issues: 19
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 30391
archived: false
flags: ["unverified"]
risk_notes: "ライセンスはGitHub APIの取得値がunknownで、READMEにもライセンス条件の記載を確認できない。利用・再配布条件は不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/heyrimsha/status/2124818450749239640"]
fetched_at: "2026-11-24T00:32:19.757493+00:00"
---

# Hunyuan-GameCraft

> 出典の確認日時: 2026-11-24 00:31 UTC ～ 2026-11-24 00:32 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- 参照画像とプロンプトに、キーボードやマウスの操作信号を組み合わせてゲーム環境の映像を生成する。READMEの推論例では、アクションを33フレームごとに指定し、`--action-list`と`--action-speed-list`で操作と移動量を渡す。アクション列を長くして映像を延長できると説明されている。

## 目的・背景

- READMEでは、ゲーム映像生成における動き、物理的なリアリティ、長期一貫性、効率の課題に対し、カメラ操作と移動操作を共通のカメラ表現にまとめ、履歴条件付けによって映像を延長する枠組みとして紹介されている。これらの効果はREADME上の説明であり、独立した実測結果ではない。

## 依存関係

- READMEのLinux手順では、Python 3.10、PyTorch 2.5.1、torchvision 0.20.0、torchaudio 2.5.1、PyTorch CUDA 12.4、requirements.txtの依存パッケージを指定。高速化用にCUDA 11.8以上のFlashAttention v2を導入する手順も記載。任意でFP8最適化やSageAttentionを利用できるとされる。

## 実行条件

- README記載の要件はCUDA対応NVIDIA GPUとLinux。最低GPUメモリは24GB（非常に遅い）、より良い生成品質には80GBを推奨し、8基のH20/H800 GPU環境でテストしたと記載。単一GPUでの低VRAM推論にも別項目があるが、提示されたREADME抜粋にはその手順の詳細が含まれていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのLinux向け手順に従い、リポジトリを取得してPython 3.10のconda環境を作成し、PyTorchと依存パッケージを導入する。続いてREADMEが案内する重みを用意し、`torchrun`で`hymm_sp/sample_batch.py`を実行する。掲載例は8 GPUを使い、`--image-path`、`--prompt`、`--action-list`、`--action-speed-list`などを指定する。

## 変更履歴

- 2026-12-05: 初回登録
