---
name: "ComfyUI-Banzhang-All"
genre: "video-gen"
url: "https://github.com/banzhangcaptain/ComfyUI-Banzhang-All"
repo: "banzhangcaptain/ComfyUI-Banzhang-All"
license: "GPL-3.0"
stars: 296
language: "Python"
created: "2026-11-12"
updated: "2026-12-31"
forks: 40
open_issues: 0
commits_30d: 50
commit_cadence: "daily"
commits_90d: 89
size_kb: 14545
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能・性能は作者の説明であり、独立した実機検証は確認していません。MiniMax H3モデル重みには別ライセンスが適用され、地域・収益条件があります。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/ren_ai_coach/status/2138526923646980455"]
fetched_at: "2026-12-31T10:04:56.814481+00:00"
---

# ComfyUI-Banzhang-All

## 出来ること

- MiniMax H3モデルによる動画生成向けのComfyUIカスタムノード群。READMEでは、複数セグメントの継続生成、Director Studio、VRAM管理、テキスト・字幕ツール、動画の色補正、MAGI-2 Studioなどを紹介しています。作者は「three-pass」ワークフローにより6 GB GPUでも高解像度動画を生成できると説明していますが、独立検証はありません。

## 目的・背景

- H3およびMAGI-2の各工程をComfyUI内で扱い、動画生成や編集に使う機能をまとめたノードパックです。

## 依存関係

- Python依存関係はリポジトリの`requirements.txt`を参照します。Director Studioの継続生成処理は同梱の`_h3mc/`（GPLv3）に依存します。MiniMax H3のモデル重み、NVIDIA VFX/DLSS/Topazの専有エンジン・バイナリ、フォントはリポジトリに含まれず、それぞれ別途の入手と条件確認が必要です。

## 実行条件

- ComfyUIの`custom_nodes/ComfyUI-Banzhang-All`に配置し、ComfyUIを完全に再起動します。`js/`配下を変更した場合はブラウザーでCtrl+F5も必要とREADMEにあります。対応OSやGPU要件の詳細は、提示されたREADME本文では確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリを`ComfyUI/custom_nodes/ComfyUI-Banzhang-All`に配置します。
2. `requirements.txt`に記載されたPython依存関係を確認します。
3. ComfyUIを完全に再起動します。`js/`を変更した場合はCtrl+F5も実行します。
4. `workflows/`内のJSONをダウンロードし、ComfyUIにドラッグしてワークフローを読み込みます。

## 変更履歴

- 2026-12-31: 初回登録
