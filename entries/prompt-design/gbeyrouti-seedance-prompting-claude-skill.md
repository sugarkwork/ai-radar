---
name: "Seedance 2.5 Prompting — Claude Skill for Seedance prompt design"
genre: "prompt-design"
url: "https://github.com/gbeyrouti/seedance-prompting-claude-skill"
repo: "gbeyrouti/seedance-prompting-claude-skill"
license: "MIT"
stars: 15
language: "unknown"
created: "2026-08-10"
updated: "2026-08-10"
forks: 3
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 735
archived: false
flags: ["unverified"]
risk_notes: "READMEの性能・対応機能・モデル仕様の一部はリポジトリ作者による説明であり、独立検証は未確認。README添付文面は末尾が途中で切れているため、README全体の照合はできない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/beautysheep1/status/2137412728998519048"]
fetched_at: "2026-12-28T08:20:28.991642+00:00"
---

# Seedance 2.5 Prompting — Claude Skill for Seedance prompt design

## 出来ること

- Seedance 2.5および2.0向けのプロンプトを作成するClaude Skill。READMEによると、6ブロック構成、最大50件の参照素材への役割指定、長尺動画の段階構成、リアリズム調整、音声構文、編集・延長・トランジション、症状別の修正表を扱う。

## 目的・背景

- 作者は、一般的な商用映像風の出力や、長い動画での人物・カメラのドリフトを避けるため、形容詞を重ねるより段階構成やカメラ・音声・参照素材の明示を勧めている。これらはREADMEに記された作者の説明で、独立した効果検証は確認できていない。

## 依存関係

- Claude Skillとして利用する。READMEはClaude.ai / Claude Desktopへの.skillファイルのアップロード、Claude Codeのskillsディレクトリへの配置、Claude Agent SDKでのskillsディレクトリ指定を案内している。

## 実行条件

- README記載の対象はSeedance 2.5および2.0で、Dreamina、Jimeng、Doubao、BytePlus ModelArk、Volcano Ark、fal.aiでの利用を掲げる。生成プロンプトは英語と説明されている。各サービスでの現在の提供状況や利用条件はREADMEだけでは確認できない。

対応言語: READMEは生成プロンプトを英語とし、Seedanceのプロンプト言語は英語または中国語と記載。Claudeへの依頼言語は任意とする作者説明がある。（出典: https://github.com/gbeyrouti/seedance-prompting-claude-skill）
日本語対応: Claudeへの依頼言語として日本語を含む任意の言語を利用できるとREADMEは主張している。一方、生成プロンプトは英語とされる。（出典: https://github.com/gbeyrouti/seedance-prompting-claude-skill）

## 最短手順

- README記載の手順: `seedance-25-prompting.skill`を取得し、Claude.ai / Claude DesktopではSettings → Capabilities → Skillsからアップロードする。Claude CodeではSkillフォルダをskillsディレクトリに置く。利用時は作りたい動画の内容や素材を伝えてプロンプト作成を依頼する。

## 変更履歴

- 2026-12-28: 初回登録
