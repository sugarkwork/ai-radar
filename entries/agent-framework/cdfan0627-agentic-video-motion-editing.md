---
name: "Agentic Video Motion Editing with Point Tracks"
genre: "agent-framework"
url: "https://github.com/cdfan0627/Agentic-Video-Motion-Editing"
repo: "cdfan0627/Agentic-Video-Motion-Editing"
license: "Apache-2.0"
stars: 31
language: "Python"
created: "2026-12-10"
updated: "2026-12-12"
forks: 1
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 25405
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能説明と要件に基づく登録。独立した実機動作確認および効果の検証は行っていない。動画生成モデルは832×480・49フレーム・16 fpsに限定される。セットアップでは約200 GBの生成モデル重みを取得し、全体で約250 GBのディスクが必要と記載。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Machinedelusion/status/2131435593183994086"]
fetched_at: "2026-12-27T16:10:39.324432+00:00"
---

# Agentic Video Motion Editing with Point Tracks

## 出来ること

- 動画内の動きを点軌跡として測定し、エージェントが編集先の軌跡を作成、軌跡条件付き動画変換モデルが入力動画と編集前後の軌跡から編集動画を生成する構成。テキスト指示に加え、ユーザーヒント、動き参照動画、物理シミュレーションを利用できる。README記載の対応入力は832×480、16 fps、49フレーム（約3.06秒）。

## 目的・背景

- 見た目の変更ではなく、動画中の物体や点の動きを編集することを目的とする。READMEでは、点軌跡を編集内容の表現としてエージェントと動画変換モデルを組み合わせる方法を説明している。

## 依存関係

- READMEには、SAM 3.1、AllTracker、ViPE、Depth Pro 2の視覚ツール、Go-with-the-Trackの重みと独自LoRA、Codex CLIまたはClaude Codeが記載されている。物理モードではBlender 5.2、Taichi、Warpも使用。SAM 3.1チェックポイントはHugging Faceでアクセス申請が必要。

## 実行条件

- Linux x86-64、NVIDIA GPU、CUDA 12.8 toolkit、conda、git、curl、ffmpeg、ffprobeが必要。READMEでは視覚ツールに48 GB GPU、生成器にCPUオフロード時48 GB GPUまたはGPU上にモデルを保持する場合約80 GB GPU、加えて約128 GBのCPU RAM、ディスク合計約250 GBを記載。Pythonは3.11以上。エージェントのLandlockサンドボックスにはLinux 6.7以上が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、リポジトリをcloneし、`pip install -r requirements.txt`を実行。Hugging FaceでSAM 3.1へのアクセスを申請してログイン後、`bash scripts/setup_tools.sh`と`bash scripts/setup_generator.sh`を実行する。物理モードを使う場合は`bash scripts/setup_physics.sh`も実行。エージェントCLIにログインしてから、例として `python run.py --video examples/draw_letter/video.mp4 --prompt-file examples/draw_letter/prompt.txt` で実行する。

## 変更履歴

- 2026-12-27: 初回登録
