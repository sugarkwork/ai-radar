---
name: "MAGI-2"
genre: "video-gen"
url: "https://github.com/SandAI-org/MAGI-2"
repo: "SandAI-org/MAGI-2"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEの取得内容が途中で切れているため、見えている範囲以降の記載は未確認です。READMEにはライセンスバッジがありますが、利用条件の本文は確認できません。 GitHub APIでライセンスを確認できていません。"
stars: 167
forks: 9
open_issues: 1
size_kb: 2249
language: "Python"
created: "2026-12-28"
updated: "2026-12-28"
archived: false
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/NFT_Chen/status/2137656928520294588"]
fetched_at: "2026-12-28T23:10:47.481793+00:00"
---

# MAGI-2

## 出来ること

- READMEでは、テキスト、プロンプトと初期フレーム画像、または参照画像・動画・音声から、映像と音声を一度の生成処理で作るモデルの推論コードと説明されています。

## 目的・背景

- 作者はMAGI-2をオープンな動画生成に関する継続的な取り組みの一部と説明しています。これはREADME上の作者の説明です。

## 依存関係

- README記載の要件はPyTorch 2.9、CUDA 13.0、flash-attn 2.7.4以降、cuDNN 9.15以降、requirements.txt内のPythonパッケージです。テキストエンコーダーにはtransformers==5.17.0が必要とされています。

## 実行条件

- READMEはGPU 8基、各GPU約240 GBのメモリを要件として挙げ、80 GBまたは141 GBのGPUでは重みを保持できないと説明しています。チェックポイントを所定のディレクトリに用意し、torchrunで推論エントリーポイントを起動する手順が記載されています。これらはREADMEの記載で、独立した実機検証ではありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、環境を用意して `pip install -r requirements.txt` を実行し、MAGI-2本体と各VAE・テキストエンコーダーのチェックポイントを `ckpt/` 以下に配置します。その後、単一クリップなら `torchrun --nproc_per_node=8 inference/pipeline/entry.py --prompt "a red fox in snow" --resolution 540p --fps 12.5 --seconds 15 --aspect-ratio 9:16 --output output/` のように起動します。

## 変更履歴

- 2026-12-28: 初回登録
