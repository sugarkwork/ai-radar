---
name: "2D-in-3D Animated Shorts — Antigravity Free Skill"
genre: "coding-agent"
url: "https://github.com/SandeshYaar/antigravity-animated-shorts"
repo: "SandeshYaar/antigravity-animated-shorts"
license: "MIT"
stars: 39
language: "TypeScript"
created: "2026-12-06"
updated: "2026-12-09"
forks: 4
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 6
size_kb: 47800
archived: false
flags: ["unverified"]
risk_notes: "「Proven on」とする短編の制作実績や出力品質はREADME作者の説明であり、独立検証はしていない。参照フレームはスタイル研究用のみとREADMEに記載されている。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2131652778036695538"]
fetched_at: "2026-12-27T11:25:58.843401+00:00"
---

# 2D-in-3D Animated Shorts — Antigravity Free Skill

## 出来ること

- READMEによると、Google Antigravity向けスキルが、話題・事実の調査、脚本、音声、ショット計画、静止画制作、レンダリングまでの制作工程を案内する。Three.jsをRemotion内で使い、2Dキャラクターをカラフルな3D空間に配置した縦型アニメーション短編をローカルPCでレンダリングする構成。

## 目的・背景

- AI動画生成器を使わず、2D-in-3Dのアニメーション短編を制作するためのAntigravityスキルとして紹介されている。READMEには、橋を題材にした60秒のデモ短編と、そのソーステンプレートが含まれるとの説明がある。

## 依存関係

- README記載の要件はRemotion、@remotion/three、Node、Python 3、ffmpeg。

## 実行条件

- リポジトリを ~/.gemini/config/skills/cartoon-3d-short/ に配置し、Google Antigravityでスキルを使うよう依頼する手順がREADMEにある。READMEは、Remotionのbundle処理でpublic/（約1.3 GB）が一時フォルダーへコピーされるため、REMOTION_TMPを十分な空き容量のあるドライブ上のフォルダーに設定するよう案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリを指定のスキルフォルダーへcloneまたはZIPで配置する。2. Remotion、@remotion/three、Node、Python 3、ffmpegを用意する。3. Google Antigravityに「Use the cartoon short skill and make a short about …」のように依頼する。4. READMEの説明では、SKILL.mdに沿って話題・事実、脚本、音声、story.tsのショット計画、静止画、レンダリングの順に進む。

## 変更履歴

- 2026-12-27: 初回登録
