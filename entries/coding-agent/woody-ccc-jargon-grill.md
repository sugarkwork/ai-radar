---
name: "Jargon Grill · 黑话采访"
genre: "coding-agent"
url: "https://github.com/woody-ccc/jargon-grill"
repo: "woody-ccc/jargon-grill"
license: "unknown"
stars: 6
language: "unknown"
created: "2026-12-22"
updated: "2026-12-22"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 12
archived: false
flags: ["unverified"]
risk_notes: "READMEに標準LICENSEファイルや利用許諾条件の記載があるかは、添付内容から確認できない。ライセンスは不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/KOF97AI/status/2136497798006902802"]
fetched_at: "2026-12-25T23:47:30.955627+00:00"
---

# Jargon Grill · 黑话采访

## 出来ること

- Codexで手動起動するスキル。曖昧な依頼を一問ずつ確認し、確認可能な専門用語と具体的なパラメータ、受入条件、停止条件を含む実行指示に整理する。利用者が指示を確認して明示的に承認してから作業を始める。

## 目的・背景

- 「剪得有节奏一点」「让界面感觉快一些」のような短く曖昧な依頼について、要件を確認して実行可能な指示に整える用途をREADMEが説明している。READMEの例では、收藏ボタンに楽観的UIを適用し、800 msの応答遅延を模擬してフィードバック表示や失敗時のロールバックを確認する条件を組み立てる。これは手順の例であり、実際のアプリでの効果を示す独立検証ではない。

## 依存関係

- READMEに外部依存関係の明記はない。Codexのユーザー技能ディレクトリへの配置と、Codexでの手動呼び出しが案内されている。

## 実行条件

- READMEの案内は、リポジトリを `~/.agents/skills/jargon-grill` にcloneし、新しいCodexチャットで `$jargon-grill` を選択して呼び出す方法。技能選択器に表示されない場合はCodexを再起動して再確認する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `mkdir -p ~/.agents/skills` を実行する。2. `git clone https://github.com/woody-ccc/jargon-grill.git ~/.agents/skills/jargon-grill` で配置する。3. 新しいCodexチャットで `$jargon-grill` を呼び出し、依頼を添える。4. GRILLで問題を確認し、REFRAMEで用語と依頼を整理、RESTATEで実行指示を提示。5. 利用者がその指示を明示的に承認した後にEXECUTEへ進む。

## 変更履歴

- 2026-12-25: 初回登録
