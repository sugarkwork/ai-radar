---
name: "video-motion-craft"
genre: "video-gen"
url: "https://github.com/vibegameengine/video-motion-craft"
repo: "vibegameengine/video-motion-craft"
license: "MIT"
stars: 18
language: "Shell"
created: "2026-09-07"
updated: "2026-09-07"
forks: 4
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 120
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/HeLi8866/status/2126553748701102353"]
fetched_at: "2026-11-28T21:33:49.778105+00:00"
---

# video-motion-craft

## 出来ること

- Remotionを使ったモーショングラフィックス、リール、イントロ、プロモーション映像、ゲームトレーラーの制作と編集、およびFFmpegを使った実写映像の編集を支援します。READMEは、レンダリング後にフレームを抽出して確認し、問題を直して再レンダリングするワークフローを説明しています。

## 目的・背景

- 映像生成で起きやすい動きや演出上の問題を、過去の手戻りから得たルールとチェックリストで防ぐことを目的としています。READMEでは、場面転換時の暗い間、重なった要素、読みづらい見出し、FFmpegでの映像トラック消失などを例示しています。

## 依存関係

- 事前の必須依存関係はないとREADMEに記載されています。用途に応じて、Remotion関連のnpmパッケージ、ffmpeg-staticとffprobe-static、任意の字幕生成用openai-whisperを導入する例があります。

## 実行条件

- Claude Codeのスキルとして利用する形式です。READMEの手順ではリポジトリを `~/.claude/skills/video-motion-craft` に配置し、Claude Codeから `/video-motion-craft` で確認します。各ツールや処理の詳しい条件は、READMEだけでは確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、リポジトリを `~/.claude/skills/video-motion-craft` に配置し、Claude Codeで `/video-motion-craft` を実行して確認することです。用途に合わせた追加パッケージは必要になった時点で導入します。

## 変更履歴

- 2026-12-04: 初回登録
