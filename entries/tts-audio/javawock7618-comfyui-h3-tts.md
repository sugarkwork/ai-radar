---
name: "ComfyUI-H3-TTS"
genre: "tts-audio"
url: "https://github.com/javawock7618/ComfyUI-H3-TTS"
repo: "javawock7618/ComfyUI-H3-TTS"
license: "MIT"
language: "JavaScript"
created: "2026-12-24"
updated: "2026-12-24"
forks: 1
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 54
archived: false
stars: 0
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/javawock7618/status/2136085914887815201"]
fetched_at: "2026-12-24T14:49:50.343755+00:00"
---

# ComfyUI-H3-TTS

## 出来ること

- ComfyUIでMiniMax-H3を使い、音声のみのTTS生成、または入力動画をガイドにしたV2A音声生成を行うカスタムノード。READMEによると、V2Aでは動画フレームを出力画像として渡し、生成音声とともに動画保存ノードへ接続できる。長文向けの連鎖コンテキスト窓や参照画像スロットも備えると説明されている。これらの機能・性能の説明はREADME記載であり、独立した動作検証ではない。

## 目的・背景

- 既存のワークフローをComfyUIカスタムノードにまとめ、TTSと動画ガイド付き音声生成を扱うことを目的としている。投稿者は、従来より高性能で使いやすくなったと述べているが、その比較評価は確認できていない。

## 依存関係

- READMEでは、MiniMax-H3 diffusion model、Qwen3-VL text encoder、MiniMax-H3 Video VAE、MiniMax-H3 Audio VAEを必須入力としている。参照音声と外部プロンプト入力は任意。

## 実行条件

- ComfyUIのcustom_nodesへGit cloneして導入し、ComfyUIを再起動してブラウザーをハードリロードする手順がREADMEにある。Nodes 2.0 UIにはFrontend 1.61+が必要とREADMEに記載。必要なモデル一式の入手先、ハードウェア要件、対応OSは提示されたREADME本文から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUI/custom_nodesで `git clone https://github.com/javawock7618/ComfyUI-H3-TTS.git` を実行し、ComfyUIを再起動してブラウザーをCtrl+F5でハードリロードする。ノードへmodel、clip、vae_video、vae_audioを接続する。TTSは動画を読み込まずに実行し、V2AはTarget Videoへ動画を読み込んで実行する。

## 変更履歴

- 2026-12-24: 初回登録
