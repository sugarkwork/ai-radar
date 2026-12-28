---
name: "真实视频提示词.skill"
genre: "prompt-design"
url: "https://github.com/zhouwei713/seedance-prompt"
repo: "zhouwei713/seedance-prompt"
license: "MIT"
language: "unknown"
created: "2026-07-07"
updated: "2026-08-04"
forks: 58
open_issues: 2
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 33
archived: false
flags: ["unverified"]
risk_notes: "READMEの例や「AI感を除く」等の効果は作者の説明であり、生成結果の実用性・再現性は未確認。対応エージェントや動画モデルはREADMEの記載に基づく。"
stars: 357
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/beautysheep1/status/2137412728998519048"]
fetched_at: "2026-12-28T08:21:55.355365+00:00"
---

# 真实视频提示词.skill

## 出来ること

- AI動画生成向けに、実写素材らしい背景設定や撮影上の特徴を含むプロンプトを組み立てる。READMEでは、人物の一貫性、場所、視覚・撮影スタイル、時間軸、音声、目標を含む7要素に分け、機材の特性や撮影時の不完全さ、環境音、負の制約を記述する方法を紹介している。Seedance、Sora、Kling、Runway、Veo向けなどの用途はREADME記載。効果の独立検証はない。

## 目的・背景

- 作者は、抽象的な画質・雰囲気語だけでなく、誰が何の機材で撮影した素材か、現場で何が起きたかをプロンプトに含める方法論として説明している。READMEの例では、機材由来の画面特性や時間軸上の小さな動作を具体化する。

## 依存関係

- READMEには特定の外部ライブラリや実行時依存関係の記載はない。HermesのSkillとして導入する方法と、Skillまたは長いプロンプトに対応するエージェント環境で使う方法が記載されている。

## 実行条件

- README記載の方法は、HermesへGit cloneして再起動または新しい会話を開始する方法、またはSKILL.mdをClaude、Codex、Cursor、OpenCode等のSkill/long prompt対応環境に配置する方法。READMEはSeedance、Sora、Kling、Runway、Veo等の動画生成プロンプト用途を挙げている。個別環境の対応状況や追加条件は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリのSKILL.mdとreferences内の資料を利用環境に配置する（Hermesの場合はREADME記載のgit cloneコマンドを使用）。2. 動画の場面と希望する素材感を入力する。3. 人物、場所、視覚スタイル、撮影スタイル、時間軸、音声、目標を具体化し、機材由来の特徴や非完璧な出来事を含める。READMEはこれらをプロンプト設計の手順として説明している。

## 変更履歴

- 2026-12-28: 初回登録
