---
name: "video2rig"
genre: "3d-motion"
url: "https://github.com/canitcode/video2rig"
repo: "canitcode/video2rig"
license: "AGPL-3.0"
stars: 350
language: "Python"
created: "2026-10-23"
updated: "2026-11-03"
forks: 70
open_issues: 10
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 742
archived: false
flags: ["unverified"]
risk_notes: "READMEの手順と性能・動作例は作者の説明です。独立した実用性・再現性の確認はありません。"
type: "repo"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/AnthonyCReyes/status/2132022964166242625"]
fetched_at: "2026-12-15T01:39:19.958768+00:00"
---

# video2rig

## 出来ること

- 公式READMEによると、Blender上の自分の3Dモデルとリグを使い、開始画像から生成した動画の動きを骨格へ再構成します。結果は編集・リタイミング・書き出しができるBlender Actionです。小道具の追跡や、自動リグ作成にも対応すると説明されています。これらはREADMEに記載された機能説明で、独立検証済みの評価ではありません。

## 目的・背景

- 作者は、AI動画の動きを手作業で点指定せず、既存のキャラクターリグに適用する用途として説明しています。READMEには、モデルごとに関節読取器を学習し、その後の動画を関節単位で読み取ってリグへ適合させる方法が記されています。

## 依存関係

- README記載の要件はBlender、Python 3.10〜3.12、numpy、scipy、opencv-python、threadpoolctl、transformers 5、auto-rig用のnetworkxとscikit-image、CUDA対応PyTorch、ffmpegです。読取器の初回学習には約85 MBのDINOv2-smallをHugging Face Hubから取得し、旧方式のトラッカーでは初回に重みを取得すると説明されています。

## 実行条件

- READMEはBlender 5.1でテスト済み、最近の4.xも動作する見込みと記載しています。読取器の学習にはNVIDIA RTX 30シリーズ以降を推奨し、作者はRTX 5070 Ti LaptopとRTX 4070でのテストを報告しています。動画生成は別途オンラインサービスを使い、開始フレームを指定できる方式が必要とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのPowerShell例では、まず `python -m pip install -r requirements.txt` で依存関係を入れ、CUDA版PyTorchとffmpegを用意します。次に `creature.json` を作成し、Blenderでリグを書き出して開始画像をレンダリングします。`python -m video2rig.reader.prepare my_troll --blend model.blend --steps 9000` でモデル用読取器を学習し、開始画像から動画を生成して所定のclipsフォルダーに保存します。続けて `python -m video2rig run my_troll stagger` を実行し、最後にBlenderの `import_motion.py` で出力をActionとして取り込みます。READMEは学習手順を省略しないよう指示しています。

## 変更履歴

- 2026-12-15: 初回登録
