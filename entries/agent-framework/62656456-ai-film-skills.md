---
name: "Open Film Skills"
genre: "agent-framework"
url: "https://github.com/62656456/ai-film-skills"
flags: ["unverified"]
risk_notes: "動画モデル・アカウント・利用枠は同梱されない。実際の画像・動画生成にはホスト側の対応ツールと実行条件が必要。READMEの提示範囲では対応OSや具体的なインストールコマンドを確認できない。"
repo: "62656456/ai-film-skills"
stars: 269
forks: 41
open_issues: 3
size_kb: 290189
language: "Python"
created: "2026-08-16"
updated: "2026-11-06"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 11
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/369Serena/status/2133889287817236894"]
fetched_at: "2026-12-23T12:08:29.342635+00:00"
---

# Open Film Skills

## 出来ること

- 脚本・演出、絵コンテ、人物・場景・小道具の設計、映像ジャンル別の視覚設計、動画プロンプト作成、制作進行などを支援する22個の独立したAgent Skills。19個が通常、3個が実験用。3D白模によるプリビズも含む。

## 目的・背景

- 創作の各工程を個別に呼び出し、確定した脚本・資産・撮影判断を次工程へ引き継ぐための指示パッケージ。READMEでは実際の映像制作は明示的な依頼とツール・権限がある場合に進めるとしている。

## 依存関係

- 実画像・動画の生成やプリビズにはホスト側の対応ツールが必要。モデル、アカウント、利用枠は同梱されない。個別ツールの依存パッケージは提示READMEでは不明。

## 実行条件

- Agent Skillsの指示パッケージを読み取り実行できるホストが必要。実際の動画制作には利用可能な生成・編集ツールと権限が必要。実験用パッケージは別途選択して導入する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの技能一覧から目的の技能を選び、リンク先の説明を読む。例えば分鏡なら ai-storyboard-director を選び、既存の物語や演出案、確定済みの条件を渡して分鏡を依頼する。実際の動画が必要な場合は、利用可能なツールと権限を確認して produce-ai-video に明示的に依頼する。

## 変更履歴

- 2026-12-23: 初回登録
