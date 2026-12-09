---
name: "歸藏 Game Skill"
genre: "coding-agent"
url: "https://github.com/op7418/guizang-game-skill"
repo: "op7418/guizang-game-skill"
license: "AGPL-3.0"
stars: 570
language: "JavaScript"
created: "2026-11-11"
updated: "2026-11-11"
forks: 88
open_issues: 3
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 95749
archived: false
flags: ["unverified"]
risk_notes: "作者は、このSkillを一つのプロジェクトで完全に実施したと説明し、完成品質は保証しないとしている。README記載の制作時間・トークン数・デモ機能は作者の報告であり、独立検証は未確認。"
type: "repo"
added: "2026-12-09"
first_seen: "2026-12-09"
sources: ["https://x.com/Ryrenz/status/2121091943664926867"]
fetched_at: "2026-12-09T21:42:32.220380+00:00"
---

# 歸藏 Game Skill

## 出来ること

- READMEでは、Claude CodeやCodexなどのAIコーディング支援ツールに導入して、ブラウザーで遊べる3Dアクションゲームの制作を支援するSkillと説明されている。計画、素材、アニメーション、戦闘の手触り、音声、パッケージ化の工程や、制作中の画面確認に関する手順を含む。

## 目的・背景

- 作者は、デモゲーム「雾锁山门」の制作で経験した問題と手法をSkillにまとめ、AIによるゲーム制作の試行錯誤を減らすことを目的としていると説明している。デモ制作には約6時間、約4.5億Tokenを要したとの記載も作者の報告である。

## 依存関係

- Node.js 18以上がローカルサーバーとパッケージ化に必要とREADMEに記載されている。Tripo、即梦などの画像・3D素材ツールやSunoは任意で、利用できない場合は無料素材やプログラム生成で代替する手順が説明されている。

## 実行条件

- リポジトリをAIに渡してインストールする方法、または `git clone https://github.com/op7418/guizang-game-skill ~/.claude/skills/guizang-game-skill` でClaudeのSkillディレクトリに配置する方法が記載されている。他のツールでは各ツールのskillsディレクトリに配置する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリを対象AIのskillsディレクトリに配置する。2. 作るゲームの題材・視点・範囲を伝え、利用可能な素材ツールも伝える。3. README記載の流れ（調査と計画、設定と素材、動作、手触りとエフェクト、音声とパッケージ化）に沿って進める。作者は、制作中に繰り返し試遊して意見を伝える必要があると説明している。

## 変更履歴

- 2026-12-09: 初回登録
