---
name: "MiniMax-H3 ComfyUI Workflows"
genre: "video-gen"
url: "https://github.com/sepiablue-ai/minimax_h3_workflows"
repo: "sepiablue-ai/minimax_h3_workflows"
license: "MIT"
stars: 53
language: "unknown"
created: "2026-08-20"
updated: "2026-12-02"
forks: 6
open_issues: 0
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 15
size_kb: 162
archived: false
flags: ["unverified"]
risk_notes: "README記載の生成時間、VRAM使用量、品質評価は作者による報告で、独立した再現確認はしていない。必要なモデル、カスタムノード、環境の全条件はREADME抜粋から確認できない。"
type: "repo"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/sep_is_heim/status/2121912038415008009"]
fetched_at: "2026-12-18T17:11:57.000174+00:00"
---

# MiniMax-H3 ComfyUI Workflows

## 出来ること

- MiniMax H3向けのComfyUIワークフローを掲載。READMEでは、FL2VA（最初と最後のフレームから動画生成）、Ref2VA（複数の参照画像を使った動画生成）、VideoRef（画像と動作参照動画を使った生成）、DWPoseやFun ControlNetによるポーズ制御を紹介している。FastH3 VSAを用いるワークフローや、動画のアップスケール例も掲載。

## 目的・背景

- READMEは、RTX 4070 12GBなど12GB VRAM環境向けのワークフロー集と説明している。生成時間、VRAM使用量、品質に関する数値はREADME中の作者報告であり、独立検証済みの結果ではない。

## 依存関係

- ComfyUIを使用する。掲載ワークフローによって追加ノードやモデルが異なる。READMEには、X2 VAE構成にComfyUI-H3-X2-Stream、DWPose構成にcomfyui_controlnet_aux、FastH3構成にVSA関連環境やモデルなどの記載がある。各ワークフローに必要な依存物の完全な一覧は、このREADME抜粋だけでは確認できない。

## 実行条件

- READMEでは、最速の例をRTX 4070 12GB環境で説明している。FastH3 FHD例は1080×1920、124フレーム、24fpsの設定として記載されている。必要なVRAMや実行条件はワークフローごとに異なる可能性があり、記載された速度・使用量は作者報告。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従い、対象のComfyUIワークフローJSONを選び、対応するComfyUI環境・モデル・追加ノードを用意して読み込む。API形式とWeb UI形式のファイルが掲載されている。README抜粋には、各構成の依存物を揃える完全な導入手順までは含まれていない。

## 変更履歴

- 2026-12-18: 初回登録
