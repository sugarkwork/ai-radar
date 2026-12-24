---
name: "PAN 2 for Forge Neo"
genre: "video-gen"
url: "https://github.com/eduardoabreu81/pan2-forge-neo"
repo: "eduardoabreu81/pan2-forge-neo"
license: "AGPL-3.0"
stars: 0
language: "Python"
created: "2026-11-12"
updated: "2026-12-20"
forks: 0
open_issues: 0
commits_30d: 14
commit_cadence: "weekly"
commits_90d: 23
size_kb: 10186
archived: false
flags: ["unverified"]
risk_notes: "READMEではWork in progressとされている。PAN 2は29 billion parametersで、大容量GPUメモリとシステムRAMが必要と記載されているが、必要量は示されていない。実機での動作は未確認。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/ai_hakase_/status/2123313582259499190"]
fetched_at: "2026-12-24T22:47:13.749368+00:00"
---

# PAN 2 for Forge Neo

## 出来ること

- Forge NeoまたはreForge上でPAN 2とFastPAN2を使い、テキストから、または画像を先頭フレームとして動画を生成する拡張。READMEは最大20秒、24 FPS、MP4出力を説明している。FastPAN2は8ステップで動作すると記載。

## 目的・背景

- PAN 2の動画生成をForge Neoのtxt2img/img2img環境で利用できるようにする拡張。reForgeでは、画像を先頭フレームに指定する機能、既定のnegative prompt、記述を保持する処理、Family defaults設定などを追加するとREADMEは説明している。

## 依存関係

- Forge Neoのneo branch version 2.32以降、またはreForgeが必要。PAN 2/FastPAN2のモデル、共有のtext encoder、VAEを別途配置する。READMEに示されたファイルはPAN 2またはFastPAN2のINT8 ConvRotモデル、qwen3.5_9b_int8_convrot、wan2.2_vae。GGUFと公式配布の分割ファイルは非対応と記載。

## 実行条件

- READMEはPAN 2を29-billion-parameter modelとし、大容量GPUと十分なシステムRAMを推奨しているが、必要な具体的容量は示していない。Forge Neo/reForgeの指定バージョン条件を満たさない場合、拡張は無効になると記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Forge NeoまたはreForgeのExtensions → Install from URLで `https://github.com/eduardoabreu81/pan2-forge-neo` を指定してインストールし、WebUIを再起動する。README記載のモデルを所定の `models/Stable-diffusion`、`models/text_encoder`、`models/VAE` フォルダに配置して、txt2img/img2imgから利用する。

## 変更履歴

- 2026-12-24: 初回登録
