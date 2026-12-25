---
name: "ComfyUI MiniMax H3 Timeline Director"
genre: "video-gen"
url: "https://github.com/Songssx/ComfyUI-MiniMaxH3-TimelineDirector"
flags: ["unverified"]
risk_notes: "速度・画質・音声保持率は作者の報告で、独立実測は未確認。元投稿にあるWindowsのUTF-8パス対応と分段交接の調整は、提供READMEの範囲では確認できない。"
repo: "Songssx/ComfyUI-MiniMaxH3-TimelineDirector"
stars: 844
forks: 88
open_issues: 24
size_kb: 989
language: "Python"
created: "2026-08-22"
updated: "2026-12-25"
archived: false
license: "GPL-3.0"
commits_30d: 9
commits_90d: 15
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ahab_developer/status/2133452681427705928"]
fetched_at: "2026-12-25T08:17:08.917840+00:00"
---

# ComfyUI MiniMax H3 Timeline Director

## 出来ること

- MiniMax H3のテキスト・画像・音声参照による動画生成、動画編集、人物置換、動作転送、リップシンク、分割長尺生成を一つのワークフローで扱う。SelfLift二段階サンプリングとTela推論エンジンの利用にも対応するとREADMEは説明している。

## 目的・背景

- 分割生成時に前区間のAV latent末尾を引き継ぎ、重複を除去して映像と音声を同期して結合する。Locked Original Audioでは元音声を時間軸に沿って注入する。作者は1536×832、29秒の生成に約10分という測定例を掲載している。速度はGPUや設定に依存する。

## 依存関係

- ComfyUIとMiniMax H3のモデルが必要。二段階生成にはH3 Latent Upscalerを使用する。Telaを使う場合はパッチ済みv0.5.26ランタイムが必要で、未配置や非対応設定では標準ComfyUIサンプリングに切り替わる。

## 実行条件

- Windows x64の配布済みTela DLLはNVIDIAドライバーR580以降とPyTorch cu130またはCUDA 13 Toolkitを要求する。対応チェックポイントはint8、int8_convrot、bf16、w4a4、w4a8、nvfp4。fp8_scaledは非対応。Tela使用時はcfg=1.0、highres_tiling無効、マスクやフックのない単一のpositive conditioningが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEのAll-in-One Full Timeline Director workflow JSONをComfyUIで開く。2. 必要に応じてTwo-stage samplingを有効化し、H3 Latent Upscalerを選択する。8ステップなら高解像度側を2ステップに設定する例がある。3. WindowsでTelaを使う場合は指定のv0.5.26 ZIPをプラグイン直下に展開し、tela_runtime/director/tela.dllの存在を確認してComfyUIを再起動する。4. コンソールでsingle-stage completeまたはtwo-stageの完了ログを確認し、fallback to ComfyUIがあれば理由を確認する。

## 変更履歴

- 2026-12-25: 初回登録
