---
name: "Crafty Studio"
genre: "video-gen"
url: "https://github.com/The-Anthropocene/crafty-studio"
repo: "The-Anthropocene/crafty-studio"
license: "unknown"
stars: 0
language: "Python"
created: "2026-12-21"
updated: "2026-12-22"
forks: 1
open_issues: 0
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 8
size_kb: 1391
archived: false
flags: ["unverified"]
risk_notes: "READMEのVRAM使用量、画質、速度、同期精度などの性能・効果は作者の説明であり、独立した実測として確認していません。READMEの提示範囲ではライセンスの記載を確認できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/aiaicreate/status/2135192014249758728"]
fetched_at: "2026-12-22T02:44:14.871944+00:00"
---

# Crafty Studio

## 出来ること

- READMEによると、ComfyUI向けのMiniMax H3動画生成ノード群、ワークフロー、ライブプレビュー、Showrunner Studio、動画の補正・書き出し機能を提供します。これらの機能・性能の説明は作者によるものです。

## 目的・背景

- 作者は、12 GB・16 GB級のGPUでMiniMax H3の動画生成や高解像度化、仕上げ処理を行うことを目的として説明しています。記載されたメモリ使用量や性能向上は独立検証されていません。

## 依存関係

- READMEのクイックスタートではComfyUIにカスタムノードを配置し、`requirements.txt`をインストールします。HeadGroupQKVなどの追加ノードパックは推奨または用途に応じて任意とされています。モデルファイルも別途ComfyUIの所定フォルダーへ配置します。

## 実行条件

- READMEはWindowsの起動例としてPythonでComfyUIを起動するコマンドを掲載しています。GPUやモデルなどの要件はREADMEに記載された説明に依存し、実機での動作は確認していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ComfyUIの`custom_nodes`へ移動し、`git clone https://github.com/The-Anthropocene/crafty-studio.git crafty-studio`を実行します。2. `pip install -r crafty-studio/requirements.txt`を実行します。3. README記載のモデルをComfyUIの対応フォルダーへ配置します。4. ComfyUIへ`workflows/01 - Crafty H3 Video (Pure Crafty v3.1).json`を読み込み、Showrunner Directorで設定してRunします。

## 変更履歴

- 2026-12-22: 初回登録
