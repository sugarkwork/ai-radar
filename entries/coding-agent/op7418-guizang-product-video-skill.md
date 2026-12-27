---
name: "归藏 product video skill"
genre: "coding-agent"
url: "https://github.com/op7418/guizang-product-video-skill"
repo: "op7418/guizang-product-video-skill"
license: "AGPL-3.0"
stars: 1043
language: "Python"
created: "2026-09-18"
updated: "2026-10-09"
forks: 83
open_issues: 4
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 1001
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能・制作例は作者による説明で、独立した実機検証は未実施。AGPL-3.0の主ライセンスに加え、assets/fallback内のCodePilot由来コンポーネントとスタイルにはBSL 1.1が適用されるとREADMEに記載。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cryptowluha/status/2132179698633568379"]
fetched_at: "2026-12-27T02:25:34.873982+00:00"
---

# 归藏 product video skill

## 出来ること

- 製品コードベース、最近の変更、既存のUIコンポーネントやデザインを手がかりに、売り込み点の整理、台本、画面アニメーション、音楽・効果音の制作とミックス、動画書き出しまで進めるAI向けSkill。READMEによると、主な画面はコードで描画し、MP4、再編集可能な動画プロジェクト、確認用のキーフレーム、素材・音声・チェック記録を出力する。出力物の品質は自動検査だけでは確認できず、映像の視聴と音声の試聴が必要と説明されている。

## 目的・背景

- 作者は、自身がCodePilotの紹介動画を制作する際に繰り返し調整した工程をSkillにまとめたと説明している。製品固有のコンポーネントやスタイルを使い、内容が伝わるテンポの動画を組み立てることを目的としている。

## 依存関係

- README記載の内蔵スターター構成はReact、esbuild、Playwrightで画面を描画し、FFmpegでエンコードする。GSAPを主タイムラインのアニメーションに、Three.jsまたはcanvasを背景表現に使う。React、GSAP、Three.jsは動画プロジェクト側に導入する。既存製品のコンポーネントを使う場合は製品リポジトリとその依存関係も必要。外部のAIコーディングツールおよび選択した外部サービスは各自の利用条件に従う。

## 実行条件

- README記載の要件はNode.js 22以上とnpm、Python 3.9以上、FFmpeg/ffprobe、Playwright Chromium。PlaywrightのWebGL描画にはSwiftShaderを使う。対応AIコーディングツールとしてCodexとClaude CodeがREADMEに掲載されている。導入コマンドは `npx skills add https://github.com/op7418/guizang-product-video-skill --skill guizang-product-video-skill`。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npx skills add https://github.com/op7418/guizang-product-video-skill --skill guizang-product-video-skill` で導入する。2. 製品リポジトリを開き、紹介する更新範囲、画角、長さ、言語などを指定してSkillに動画制作を依頼する。3. READMEの制作工程に沿って、対象と範囲の確認、実際のコンポーネントと更新内容の調査、方向案とキーフレームの確認、カットごとの構築・静止画確認、音声制作、全体確認と書き出しを進める。依存が不足する場合は必要に応じて導入する。

## 変更履歴

- 2026-12-27: 初回登録
