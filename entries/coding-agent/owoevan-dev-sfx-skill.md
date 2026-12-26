---
name: "SFX Skill"
genre: "coding-agent"
url: "https://github.com/owoevan-dev/sfx-skill"
repo: "owoevan-dev/sfx-skill"
license: "MIT"
stars: 117
language: "Python"
created: "2026-11-22"
updated: "2026-12-25"
forks: 10
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 17
size_kb: 2356
archived: false
flags: ["unverified"]
risk_notes: "実機での動作や独立した効果測定は未確認。READMEは入力された範囲で確認し、依存関係の詳細は含まれていなかったため不明。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2132641795419119871"]
fetched_at: "2026-12-26T11:54:56.389011+00:00"
---

# SFX Skill

## 出来ること

- AIエージェントがゲーム用効果音をセット全体として設計し、各音をアタック、ボディ、低音、テールなどのレイヤーに分けて編集するためのAgent Skill。合成音、フィールド録音、手持ちの音声ファイルを素材にできる。バリエーションやループを作成し、音量を揃えて書き出す。試聴ページでは各音やバリエーション、ループ、ゲーム音楽との重ね聴きを確認し、keep/change/dropの評価やメモをエージェントに戻せる。READMEは48 kHz・24-bit WAV出力と、Godot、Unity、Unreal、Roblox、Web向けの設定マニフェストを説明している。

## 目的・背景

- ゲームの効果音を一式でまとまりのあるスタイルに設計し、後から特定の音のレイヤーを変更できるようにする。READMEによると、各音はプロジェクトファイル内の読み取り可能な項目として扱われる。

## 依存関係

- 入力されたREADMEの範囲では、依存ライブラリの一覧や詳細は確認できない。

## 実行条件

- READMEのバッジにはPython 3.10以降とある。導入方法として、Claude Codeのプラグイン手順と、Codex等での npx skills add owoevan-dev/sfx-skill が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Claude CodeではREADME記載のmarketplace追加とプラグイン導入を行う。Codex等では `npx skills add owoevan-dev/sfx-skill` を使う。2. 必要な効果音や手持ち素材の加工内容を自然文で依頼する。3. エージェントが提示する試聴ページで音やバリエーションを確認し、keep/change/dropとメモを返す。

## 変更履歴

- 2026-12-26: 初回登録
