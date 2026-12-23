---
name: "FastFrames"
genre: "video-gen"
url: "https://github.com/apple-aiml-research/ml-fastframes"
flags: ["unverified"]
risk_notes: "READMEのコードライセンスはApple Sample Code License。LingBot-World v2のコード・重みはCC BY-NC-SA 4.0。投稿の商用利用禁止という一律の説明はREADMEから確認できない。8 GPUでの遅延、ピークVRAM、NVSwitch必須条件、Apple Siliconの明示的な非対応は添付READMEでは確認できない。 GitHub APIでライセンスを確認できていません。"
repo: "apple-aiml-research/ml-fastframes"
stars: 252
forks: 20
open_issues: 0
size_kb: 95830
language: "Python"
created: "2026-11-17"
updated: "2026-11-18"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/ShenfuX/status/2122896177826033698"]
fetched_at: "2026-12-23T11:32:43.024424+00:00"
---

# FastFrames

## 出来ること

- FastFrames-S（1.3B）とFastFrames-L（14B）で480p動画を生成する。READMEによると出力は832×480、81フレーム、16fps。最適化したLingBot 1.3Bのカメラ操作デモと遅延測定も提供する。

## 目的・背景

- 自己回帰型の2ステップ動画拡散モデルで対話的な生成遅延を目指す。README掲載のFastFrames-S、1 GPU、480p、フルKVキャッシュの内訳は合計35.4ms。著者掲載の測定値であり、独立測定ではない。

## 依存関係

- READMEではuvを使用し、FastFramesと第三者モデルの重みをチェックポイントガイドに従って取得する。LingBotデモにはlingbotとdemoの追加依存を指定する。

## 実行条件

- README記載の環境はLinux x86-64、NVIDIA GPU、CUDA 12.8互換ドライバー。コードとLingBotのライセンスはそれぞれLICENSEとLICENSE_LINGBOTを参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリ直下で `uv sync` を実行し、READMEのチェックポイントガイドに従って重みを配置する。続いて `uv run python scripts/generate.py --model ff-s --checkpoint-dir checkpoints --prompt "A corgi surfing a wave at sunset" --seed 0 --output outputs/corgi.mp4` を実行する。FastFrames-Lには `--model ff-l` を指定する。

## 変更履歴

- 2026-12-23: 初回登録
