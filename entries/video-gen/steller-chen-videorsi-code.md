---
name: "VideoRSI"
genre: "video-gen"
url: "https://github.com/Steller-Chen/VideoRSI-code"
repo: "Steller-Chen/VideoRSI-code"
license: "Apache-2.0"
stars: 358
language: "Python"
created: "2026-11-30"
updated: "2026-12-02"
forks: 7
open_issues: 2
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 8716
archived: false
flags: ["unverified"]
risk_notes: "README本文はStep 2の途中で終了しているため、動画生成の後半手順や追加条件は確認できていない。READMEが説明する品質上の効果は独立実測では未確認。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Ryrenz/status/2132054173424226808"]
fetched_at: "2026-12-27T01:29:57.875369+00:00"
---

# VideoRSI

## 出来ること

- プロンプトからThree.jsの3Dシーンプログラムを作成し、実行可能な4Dセルフチェックでシーンとカメラの動きを検査して、プロキシ動画をレンダリングする。READMEの説明では、その後プロキシ動画を参照として動画モデルが最終動画を生成する。

## 目的・背景

- コードから動画を生成する際、シーンプログラムの幾何・動き・カメラの誤りが最終動画に引き継がれる問題に対し、プログラム自体を検査し、検査を通過したシーンを使ってディレクターモデルと実行ハーネスを改善する構成として紹介されている。改善効果はREADMEの著者らによる説明であり、独立実測としては確認していない。

## 依存関係

- README記載の主な構成要素はPython 3.10、PyTorch 2.7.1、CUDA 12.6互換のNVIDIAドライバー、ffmpeg 6以上、Node.js 22以上、PlaywrightとChromium、Codex CLI、vLLM 0.32.0。モデルウェイトは別途用意する。

## 実行条件

- Linux x86_64、NVIDIA GPU、Python 3.10、CUDA 12.6互換のNVIDIAドライバーが必要とREADMEに記載。ディスク容量の目安はDirector約55 GB、MiniMax-H3約210 GB、Qwen-Image-Edit約55 GB。DirectorはBF16ウェイトと128Kトークンのコンテキストが収まるようGPU台数を選ぶ。エージェントはシェルコマンドを実行するため、READMEはコンテナまたはVM内での実行を案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEのInstallationに従い環境を構築し、Director、MiniMax-H3、Qwen-Image-Editのウェイトを用意する。2. `scripts/serve_director.sh` でOpenAI互換APIのDirectorを起動する。3. 別シェルでCodex CLI設定を配置し、`python -m inference.generate_program --prompt "..." --output my_scene/ws` を実行する。4. README記載の単独レンダリング例では、sceneとvendorをwsへコピーし、`python inference/render.py video --scene ws` を実行する。Step 2の後半は添付READMEが途中で切れているため記載していない。

## 変更履歴

- 2026-12-27: 初回登録
