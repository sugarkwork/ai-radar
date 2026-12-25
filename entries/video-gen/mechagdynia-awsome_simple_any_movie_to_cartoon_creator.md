---
name: "Awsome_simple_any_movie_to_cartoon_creator"
genre: "video-gen"
url: "https://github.com/mechagdynia/Awsome_simple_any_movie_to_cartoon_creator"
repo: "mechagdynia/Awsome_simple_any_movie_to_cartoon_creator"
license: "MIT"
stars: 10
language: "Python"
created: "2026-12-06"
updated: "2026-12-13"
forks: 3
open_issues: 0
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 8
size_kb: 115
archived: false
flags: ["unverified"]
risk_notes: "出力品質、処理時間、VRAM要件、リップシンクや自動修復の効果はREADME記載の作者説明で、独立した実機検証は未確認。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2136356279190786099"]
fetched_at: "2026-12-25T13:31:51.456940+00:00"
---

# Awsome_simple_any_movie_to_cartoon_creator

## 出来ること

- READMEによると、ComfyUI、MiniMax-H3、Whisper、FFmpeg、RealESRGANを組み合わせ、ライブアクション動画を複数のアニメ風スタイルで処理してMP4にまとめるパイプライン。キャラクター・小道具・背景の参照素材を先に用意する工程、音声の文字起こしとリップシンク用マッピング、ショットのQC・修復工程も説明されている。品質や効果の独立検証は未確認。

## 目的・背景

- 作者は、ショット間でキャラクターや背景の見た目が変わること、音声に関係のない人物の口が動くことなどを抑える工程を設けた動画からアニメーションへの変換パイプラインとして説明している。

## 依存関係

- README記載の前提は、HTTP APIを有効にしたComfyUI環境とffmpeg。GPU別のワークフローに応じたモデル重みをComfyUI/models/へ用意する手順も案内されている。

## 実行条件

- READMEはNVIDIA CUDAまたはAMD ROCm対応GPU、最低8 GB VRAM、推奨16–32 GB、空きディスク約35–55 GBを要件として挙げる。実際の必要量や処理時間は環境での検証未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUIを起動し、.env.exampleを.envへコピーして設定、bash install/check_environment.shを実行する。入力動画をInput/へ置き、python3 tools/detect_gpu_and_select_workflow.py --workdir work/project_01、続けてstage1_scene_audit.py、transcribe_and_build_lipsync_map.py、render_pipeline.pyのreferencesとshots、final_pre_delivery_qc_and_repair.py、qc_and_assemble.pyを順に実行する。READMEはAIエージェント経由の実行方法も案内している。

## 変更履歴

- 2026-12-25: 初回登録
