---
name: "HMVB50 (Hermes Music Video B50)"
genre: "video-gen"
url: "https://github.com/meatposes/HMVB50"
repo: "meatposes/HMVB50"
license: "MIT"
stars: 4
language: "Python"
created: "2026-12-11"
updated: "2026-12-12"
forks: 1
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 80
archived: false
flags: ["unverified"]
risk_notes: "README記載の16 GB Intel Arc Pro B50での所要時間・性能値は作者の環境での報告であり、独立検証されていない。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/GitTrend0x/status/2133411925295784044"]
fetched_at: "2026-12-25T09:52:05.480427+00:00"
---

# HMVB50 (Hermes Music Video B50)

## 出来ること

- Hermes Agent向けスキルが、楽曲または持ち込み音源を使ったミュージックビデオ制作を進行する。READMEでは、YuE2による楽曲生成、コンセプトとセットの作成、Qwen-Image 2.1による歌手画像・背景プレート作成とコンタクトシート承認、MiniMax-H3またはInfiniteTalkによるショット生成、Demucsによるボーカル分離、ffmpegによる編集を説明している。`mv.py`はレンダリング、リトライ、組み立てとクラッシュ後の再開を担当すると記載。

## 目的・背景

- READMEの作者は、16 GBのGPUでも量子化モデルを選び、同時に一つずつ処理すれば音楽動画制作に活用できることを示すホームラボ向けプロジェクトとして説明している。約60秒の動画は10〜14ショット、832×480でGPU処理約30〜60分という値も作者の環境報告。

## 依存関係

- README記載の構成は、ComfyUI on XPU、Intel llm-scaler omni image（bmg向け、記載コミットef201d2、ComfyUI 0.43.0・torch 2.14 XPU）、ComfyUI-VideoHelperSuite、同梱のComfyUI-DemucsVocalsカスタムノード。モデルとしてQwen-Image 2.1、MiniMax-H3、YuE2 3B、Demucs等を挙げ、InfiniteTalk経路ではWan 2.1等も必要。エージェント側はPython 3.10以降、ffmpeg、ffprobeが必要。`timeline`コマンドにはOpenAI互換の音声認識サーバーが必要で、未使用なら省略可能。

## 実行条件

- READMEの作者環境ではComfyUIを`--disable-dynamic-vram`で起動し、`OMNI_COMFYUI_RESERVE_VRAM_GB=1`、ホストRAM 64 GB、int8 ConvRot／NVFP4モデルを使用。作者はB50以外でも、対象モデルをComfyUIで実行できるXPU/GPUなら利用可能と述べている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載手順: `skill/music-video`を`~/.hermes/skills/`へ、`workflows/*.json`を`~/.hermes/comfyui-workflows/`へコピーする。ComfyUIと環境変数を設定後、Hermes Agentに動画制作を依頼する。エージェントは`plan.json`を作成して`mv.py check`を実行し、歌手とセットのプレビューを出す。長時間レンダリング前にプレビューを承認し、その後`mv.py start`で本レンダリングを開始する。手動では`mv.py new`、必要なら`timeline`、`check`、`preview`、`start`、`status`を使う。

## 変更履歴

- 2026-12-25: 初回登録
