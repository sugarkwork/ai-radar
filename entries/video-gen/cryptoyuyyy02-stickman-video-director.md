---
name: "Stickman Video Director（Muse 16画風版）"
genre: "video-gen"
url: "https://github.com/CryptoYuyyy02/stickman-video-director"
flags: ["unverified"]
risk_notes: "READMEはMuse向け適配版。元投稿が述べるCodex・Claude Codeへの正式対応は、このREADMEだけでは対応範囲を確定できない。動画生成モデルの具体名、必須依存パッケージ、OS要件、API料金条件は不明。実用・再現性は未確認。 GitHub APIでライセンスを確認できていません。"
repo: "CryptoYuyyy02/stickman-video-director"
stars: 287
forks: 49
open_issues: 0
size_kb: 37730
language: "unknown"
created: "2026-11-20"
updated: "2026-11-28"
archived: false
license: "unknown"
commits_30d: 6
commits_90d: 10
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/tutuMochi/status/2136233458003570737"]
fetched_at: "2026-12-25T01:54:10.038140+00:00"
---

# Stickman Video Director（Muse 16画風版）

## 出来ること

- Muse向けに、棒人間動画を場面ごとに生成し、ナレーション、BGM、編集まで進めるSkill。READMEでは動画モデルを使うA1–A8と、素材をレイヤー化してコードで動かすB1–B8の計16画風を紹介している。字幕の区間合わせやFFmpegによる連結も制作例に含まれる。

## 目的・背景

- 長い動画を短い場面に分け、角色と画風の一貫性を保ちながら制作するための手順集。固定キャラクターと画風の記述を再利用し、場面と時系列の動作を変更する。作者は59秒の『イカロス』などの制作例を挙げている。

## 依存関係

- READMEではMuseを利用し、動画の連結や編集にFFmpegを使用した例を示す。A方式には動画生成モデルを使用する。具体的なモデル、音声生成サービス、必須パッケージとそのバージョンは記載されていない。

## 実行条件

- SkillフォルダーをMuseまたは利用するエージェントのcustom skillsディレクトリに配置する。READMEの配置例は ~/.claude/skills/stickman-video-director/。OS要件やハードウェア要件は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリのフォルダー全体をエージェントのskillsディレクトリに配置する。2. Museに棒人間動画の制作を依頼する。3. 制作方式を選び、長い動画は場面に分割する。4. 角色と画風の記述を固定して場面ごとの動作を指定する。5. ナレーションに映像を合わせ、抽出フレームで役柄の一貫性や動作順序を確認する。

## 変更履歴

- 2026-12-25: 初回登録
