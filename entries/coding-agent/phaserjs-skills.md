---
name: "Phaser Agent Skills"
genre: "coding-agent"
url: "https://github.com/phaserjs/skills"
repo: "phaserjs/skills"
license: "MIT"
stars: 7
language: "JavaScript"
created: "2026-12-07"
updated: "2026-12-10"
forks: 2
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 190
archived: false
flags: ["unverified"]
risk_notes: "READMEではSkillsがPhaser 4.3.0のAPIに照合済みと説明されている。個々のSkillsの実用性や、投稿にある「手戻りを減らす」効果は独立検証されていない。投稿本文の「33項目」とREADMEの一覧数には一致しない点があるため、掲載上はREADMEの一覧を根拠とする。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Maxdkhye/status/2132453120592789766"]
fetched_at: "2026-12-26T16:59:59.615768+00:00"
---

# Phaser Agent Skills

## 出来ること

- Phaser 4のAPIに沿ったエージェント向けSkillsを提供。Scene、アセット読み込み、Game Object、アニメーション、入力、物理、タイルマップ、レンダリング、World3Dなどの個別ガイドがある。READMEでは各SkillがPhaser 4.3.0に照合され、Phaser 3で使われていたAPIの誤用を避けるための案内を含むと説明している。

## 目的・背景

- Phaser 3の知識を使ってPhaser 4に存在しないAPIを生成する、といったバージョン差による誤りを減らすため、エージェントが必要な領域のガイドを参照できるようにする。これはリポジトリ作者の説明であり、効果の独立検証はない。

## 依存関係

- Skills CLI、Claude Codeプラグイン、Antigravityプラグイン、またはnpmで導入したPhaserパッケージ内のSkillsを利用する方法がREADMEに記載されている。利用するエージェントや導入経路に応じて条件が異なる。

## 実行条件

- Node.jsとCodexを用いる投稿例に加え、READMEはClaude Code、Cursor、Codexなどへの導入方法を説明している。リポジトリのSkills自体はAgent Skills形式のSKILL.mdファイルとして配布される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Phaser 4.3.0向けの例: `npx skills add https://phaser.io/skills/v4.3.0`。全Skillsを導入する場合は `npx skills add phaser.io`、一覧表示は `--list`、個別導入は `--skill` とSkill名を指定する。投稿にある短縮URL経由のコマンドはREADME記載の導入先と異なるため、公式READMEの手順を記載した。

## 変更履歴

- 2026-12-26: 初回登録
