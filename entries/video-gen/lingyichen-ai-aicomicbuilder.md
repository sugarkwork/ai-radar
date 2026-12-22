---
name: "AI Comic Builder"
genre: "video-gen"
url: "https://github.com/LingyiChen-AI/AIComicBuilder"
repo: "LingyiChen-AI/AIComicBuilder"
license: "Apache-2.0"
stars: 2027
language: "TypeScript"
created: "2026-03-11"
updated: "2026-04-27"
forks: 337
open_issues: 15
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 89662
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RealMarvelX/status/2135053243931582518"]
fetched_at: "2026-12-21T18:43:57.740602+00:00"
---

# AI Comic Builder

## 出来ること

- READMEでは、脚本の取り込み・作成、角色抽出と四視图生成、智能分镜、镜头ごとの参考帧または首尾帧生成、動画生成、字幕付き動画合成を備えると説明されています。多言語機能として中文・English・日本語・한국어も記載されています。

## 目的・背景

- READMEは本ソフトを「AI 驱动的漫剧生成器 — 从剧本到动画视频的全自动流水线」と説明しています。

## 依存関係

- README記載の技術構成は Next.js 16、React 19、SQLite + Drizzle ORM、pnpm、FFmpeg です。AIテキストはOpenAI/Gemini、画像はOpenAI DALL-E/Gemini Imagen/Kling、動画はSeedance/Kling/Veoを挙げています。

## 実行条件

- READMEの環境要件はNode.js 18以上、pnpmです。動画合成にはFFmpegが必要とされています。AIモデル供給元は設定画面で構成すると記載されています。

対応言語: READMEはアプリの多言語機能として中文、English、日本語、한국어を列挙しています。これはUIの言語対応としての記載で、脚本生成など各AI機能の入力・出力言語対応範囲はREADMEから確認できません。（出典: https://github.com/LingyiChen-AI/AIComicBuilder）
日本語対応: READMEに日本語が多言語機能の対応言語として記載されています。記載範囲はアプリの多言語機能であり、AIモデル機能の日本語対応を示すものではありません。（出典: https://github.com/LingyiChen-AI/AIComicBuilder）

## 最短手順

- README記載の手順は、リポジトリで `pnpm install`、`pnpm drizzle-kit push`、`pnpm dev` を実行する流れです。Dockerでは `docker compose up -d` の例もあります。

## 変更履歴

- 2026-12-22: 初回登録
