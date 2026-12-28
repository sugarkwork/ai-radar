---
name: "人物表演与视频提示词导演 Skill"
genre: "video-gen"
url: "https://github.com/zhouwei713/facial-expression-prompting"
repo: "zhouwei713/facial-expression-prompting"
license: "MIT"
stars: 62
language: "unknown"
created: "2026-07-20"
updated: "2026-07-20"
forks: 11
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 21
archived: false
flags: ["unverified"]
risk_notes: "実際の動画モデルでの出力品質や再現性は独立検証されていない。README記載の効果・適用モデルは作者の説明。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/beautysheep1/status/2137412728998519048"]
fetched_at: "2026-12-28T08:20:42.083003+00:00"
---

# 人物表演与视频提示词导演 Skill

## 出来ること

- 曖昧な人物演技の説明から、動機、感情の進行、表情・呼吸・姿勢・声、鏡頭、照明、正確な長さ、時間軸、負の制約を含む動画生成プロンプトを組み立てる。既存の場面に挿入する演技部分だけの出力や、既存プロンプトの分析・改稿にも使う。READMEではSeedance、Sora、Kling、Runway、Veoなどを用途例として挙げる。

## 目的・背景

- 感情名だけの指示では表情や動作が一斉に変化し、人物の動機と反応の因果や段階が欠けやすいという課題に対し、トリガー、目標、障害、自己防衛、感情の漏れ、頂点、余韻を一連の演技として整理する手法を提供する。記載された効果や対応モデルはREADME作者の説明であり、独立した生成結果の検証ではない。

## 依存関係

- READMEはAgent Skillとしての配置方法を説明し、CodexまたはAgent Skills対応ツールでの利用を案内している。外部ライブラリや実行時依存関係はREADMEに記載されていない。

## 実行条件

- macOS/Linuxではリポジトリを `~/.codex/skills/facial-expression-prompting` にcloneし、WindowsではPowerShellで `%USERPROFILE%\.codex\skills\facial-expression-prompting` にcloneする手順がREADMEにある。Codexではタスクを再度開いて `$facial-expression-prompting` を指定する。汎用利用ではAgent Skills対応ツールのスキル用ディレクトリに配置する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの「只使用方法」に示された `SKILL.md` と `references/facial-action-language.md`、`performance-recipes.md`、`performance-camera-language.md`、`full-video-framework.md` を読む。またはリポジトリをCodexのスキルディレクトリにcloneして、タスクで `$facial-expression-prompting` を指定する。

## 変更履歴

- 2026-12-28: 初回登録
