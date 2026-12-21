---
name: "MiniMaxDirector"
genre: "video-gen"
url: "https://github.com/imbutus/ComfyUI-MiniMaxDirector"
repo: "imbutus/ComfyUI-MiniMaxDirector"
license: "MIT"
stars: 142
language: "JavaScript"
created: "2026-08-04"
updated: "2026-09-16"
forks: 14
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 2609
archived: false
flags: ["unverified"]
risk_notes: "README末尾が途中で切れており、ワークフローを開く手順以降は確認できません。機能・動作・性能に関する記述はREADMEの説明であり、独立した実機検証ではありません。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/CY160909/status/2121134062374920453"]
fetched_at: "2026-12-21T03:32:02.378913+00:00"
---

# MiniMaxDirector

## 出来ること

- READMEでは、MiniMax H3向けのタイムライン編集ノードとして説明されています。ショット、カメラ移動、音声キューをトラック上に配置し、構造化プロンプトを生成します。READMEの説明によれば、人物や物体などの参照カードに画像・音声・動作動画を関連付けられ、プロンプト規則のlintも行います。これらは作者による機能説明で、独立実測ではありません。

## 目的・背景

- READMEによると、ComfyUIでMiniMax H3の動画生成用にショットをタイムラインで構成し、モデルが読む形式のプロンプトへコンパイルすることを目的としています。

## 依存関係

- READMEにはノードパック自体はComfyUI以外の依存なしとあります。ワークフローの任意のUpscaleスイッチは別パックを必要とし、既定ではオフです。生成にはREADME指定の4つのモデルファイルが必要です。

## 実行条件

- READMEはComfyUI 0.31.0以降を推奨条件として記載しています。ノード自体は0.30.0でも動作すると説明されていますが、ワークフローのTurboスイッチには0.31.0以降のModelSamplingAVが必要とのことです。

対応言語: READMEには中国語の動画チュートリアルが記載されています。UIやプロンプトの対応自然言語については記載を確認できません。（出典: https://github.com/imbutus/ComfyUI-MiniMaxDirector）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入手順: ComfyUI/custom_nodesで `git clone https://github.com/imbutus/ComfyUI-MiniMaxDirector.git` を実行し、ComfyUIを再起動します。次に、README指定の `minimax_h3_ref2va_pruned_int8_convrot.safetensors` を `models/diffusion_models/`、`qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors` を `models/text_encoders/`、`minimax_h3_video_vae_fp16.safetensors` と `minimax_h3_audio_vae_fp32.safetensors` を `models/vae/` に配置します。READMEでは4ファイルの配布元としてComfy-Org/MiniMax-H3を示しています。ワークフローはWorkflow → Browse Templates → minimax-directorから開くと記載されていますが、添付READMEはこの説明の途中で終わっており、後続手順は確認できません。

## 変更履歴

- 2026-12-21: 初回登録
