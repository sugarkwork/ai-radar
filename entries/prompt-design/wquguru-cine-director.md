---
name: "Cine Director"
genre: "prompt-design"
url: "https://github.com/wquguru/cine-director"
repo: "wquguru/cine-director"
license: "MIT"
stars: 52
language: "unknown"
created: "2026-12-03"
updated: "2026-12-16"
forks: 7
open_issues: 0
commits_30d: 25
commit_cadence: "daily"
commits_90d: 25
size_kb: 8584
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能・効果や生成例は作者による説明で、独立した再現・実機検証は未確認。投稿の45秒生成という記述もREADMEからは確認できない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/wquguru/status/2130555480032596102"]
fetched_at: "2026-12-28T18:40:17.904187+00:00"
---

# Cine Director

## 出来ること

- READMEによると、短いアイデアや画像・参考動画から、定妆照、三格角色卡、動画生成向けプロンプトを作るAgent Skill。A〜Kの11テンプレート、人物・道具の状態記述、ショット構成、撮影・照明・音響の指示、プロンプトの問題箇所を直すための診断ルールを収録。対応モデルとしてREADMEはMAGI-2、Seedance 2.5、MiniMax-h3などを挙げている。これらの機能説明と効果は作者の記述で、独立検証は未確認。

## 目的・背景

- 作者は、参考画像の背景が動画に残る、ショット間で人物や小道具の連続性が崩れる、人物の動きや口形が台詞に合わないといった問題を減らすため、監督用の指示や確認項目をテンプレート化したと説明している。

## 依存関係

- READMEにはClaude Code、Codex、AntigravityなどのAgentでの利用方法が記載されている。生成モデルや各サービスの利用条件、必要なアカウント・APIキー等の詳細はREADME本文から確認できない。

## 実行条件

- README記載の手動導入例はGitでリポジトリをcloneし、Claude CodeではSkillディレクトリへのシンボリックリンクを作成する方法。Codex／Antigravity等ではリポジトリを開き、AGENTS.mdとSKILL.mdを参照する方法が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、Claude CodeまたはCodexに「Install the cine-director skill from https://github.com/wquguru/cine-director」と依頼し、続けて作りたい動画の内容を伝える。手動導入では `git clone https://github.com/wquguru/cine-director.git` を実行し、Claude Codeの場合は `ln -s "$PWD/cine-director/skills/cine-director" ~/.claude/skills/cine-director` を実行する。

## 変更履歴

- 2026-12-28: 初回登録
