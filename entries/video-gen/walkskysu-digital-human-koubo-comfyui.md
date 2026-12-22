---
name: "Digital Human Koubo · 本地 ComfyUI 数字人口播"
genre: "video-gen"
url: "https://github.com/walkskysu/digital-human-koubo-comfyui"
flags: ["unverified"]
risk_notes: "READMEによると、ローカル生成でもクラウドLLMを使うAgentでは原稿や確認用の抽出フレームが外部モデルに送られる場合がある。MiniMax H3等のモデル利用条件は添付READMEだけでは確定できない。投稿にある地域制限やEU法の適用条件は未確認のため掲載しない。"
repo: "walkskysu/digital-human-koubo-comfyui"
stars: 54
forks: 8
open_issues: 0
size_kb: 51463
language: "TypeScript"
created: "2026-11-11"
updated: "2026-11-16"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 25
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/MartinSzerment/status/2121662879145279911"]
fetched_at: "2026-12-21T09:37:38.419673+00:00"
---

# Digital Human Koubo · 本地 ComfyUI 数字人口播

## 出来ること

- 写真と音声を用いたデジタル人間の口播動画制作を支援する。READMEではQwen3-TTSで音声を生成し、MiniMax H3で音声に合わせた映像を生成する構成を説明している。場景画像、B-roll、字幕、配楽、Remotionによる編集を組み合わせ、MP4にまとめる。

## 目的・背景

- ComfyUIを使ったローカル生成をAgentから操作するためのSkill。READMEではRTX 3090で40秒の動画に約40～70分を要したと作者が報告している。本人または明示的に許諾された顔と声のみを使用するよう記載されている。

## 依存関係

- ComfyUI 0.44以降、ローカルコマンドを実行できるAgent Skills対応Agent。READMEの環境確認項目にはffmpeg、Node.js、whisper、ComfyUIのモデルが含まれる。生成構成にはQwen3-TTS、MiniMax H3、Qwen Image 2.1、MiniMax Music 3などが挙げられている。

## 実行条件

- READMEの前提はVRAM 24 GBのNVIDIA GPU。WindowsのComfyUI DesktopとWSL2、またはLinuxネイティブを対象としている。作者はRTX 3090と34 GBのRAMで試したと記載。24 GB未満のVRAMは未検証。Claude Codeは作者が実測済みとし、Codexは動作見込みとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ComfyUIを導入する。
2. `git clone https://github.com/walkskysu/digital-human-koubo-comfyui.git` を実行し、リポジトリへ移動する。
3. `mkdir -p ~/.claude/skills && cp -R skills/digital-human-koubo skills/finance-explainer ~/.claude/skills/` でSkillを配置する。
4. `bash ~/.claude/skills/digital-human-koubo/scripts/doctor.sh` で環境を確認する。
5. ComfyUIを起動し、Agentに「在本地做个口播，讲 72 法则，40 秒，9:16。」と指示する。
6. GPU時間の見積もりと最初の段の映像を確認する。

## 変更履歴

- 2026-12-22: 初回登録
