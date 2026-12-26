---
name: "AURA: AUdio-dRiven streaming Avatar"
genre: "video-gen"
url: "https://github.com/kyutai-labs/aura"
repo: "kyutai-labs/aura"
license: "unknown"
stars: 81
language: "Python"
created: "2026-11-19"
updated: "2026-12-18"
forks: 12
open_issues: 2
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 5
size_kb: 275
archived: false
flags: ["unverified"]
risk_notes: "モデル重みはAURA-1.3BがCC BY-NC 4.0、AURA-5BがSnap Inc. Non-Commercial LicenseとREADMEに記載され、いずれも非商用条件。コードのライセンスはREADMEから特定できないためLICENSE.txtの確認が必要。README記載のベンチマーク値と速度は作者側の報告で、ここでは独立検証していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Machinedelusion/status/2123864706570150264"]
fetched_at: "2026-12-26T05:07:22.005702+00:00"
---

# AURA: AUdio-dRiven streaming Avatar

## 出来ること

- 1枚のポートレート画像と音声ストリームから、話している人物の動画をチャンク単位で生成する。READMEによれば、各チャンクは自身の音声だけを使い、数秒先の音声を先読みせずにストリーミング生成する。AURA-1.3Bは576p・16fps、AURA-5Bは720p・25fpsの出力仕様。

## 目的・背景

- 音声駆動のトーキングヘッド動画をストリーミングで生成する研究・実装。READMEは、50ステップの双方向教師モデルから蒸留した4ステップの因果モデルと、長時間ストリームでもメモリ使用量を一定にするrolling KV cacheを説明している。

## 依存関係

- Python環境構築にuv、実行にCUDA GPUが必要。初回利用時にHugging Face HubからAURAのチェックポイント、WanベースモデルのVAEとテキストエンコーダー、音声エンコーダー（Mimiまたはwav2vec2）を取得するとREADMEに記載。

## 実行条件

- README記載の速度測定は最適化パイプラインを使ったH100での作者報告。参照コードは`--compile`指定時に、コンパイル後のH100 1基でAURA-1.3Bが576×576で約22fps、768×512で約18fps、AURA-5Bが約12fpsと記載されている。これらは独立実測ではない。ポートレートは学習時の近い解像度へリサイズ・中央クロップされ、顔が画面の大部分を占める正方形または横長画像が適するとREADMEにある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順：`git clone https://github.com/kyutai-labs/aura.git && cd aura`、続けて`uv sync`。AURA-1.3Bは`uv run generate.py --image portrait.jpg --audio speech.wav --output out.mp4`、AURA-5Bは`uv run generate.py --model aura-5b --image portrait.jpg --audio speech.wav --output out.mp4`で実行する。`--prompt`、`--num_chunks`、`--seed`、`--compile`も利用可能と記載。

## 変更履歴

- 2026-12-26: 初回登録
