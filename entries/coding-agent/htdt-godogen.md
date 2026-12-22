---
name: "Godogen"
genre: "coding-agent"
url: "https://github.com/htdt/godogen"
repo: "htdt/godogen"
license: "MIT"
stars: 7781
language: "Python"
created: "2026-02-06"
updated: "2026-11-21"
forks: 722
open_issues: 6
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 7
size_kb: 637
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2134334444764844516"]
fetched_at: "2026-12-21T18:27:54.684684+00:00"
---

# Godogen

## 出来ること

- READMEでは、Claude Code、Codex、Antigravity向けに、ゲームやゲームエンジンで描画できる動画・インタラクティブ3Dを制作するためのスキルを提供すると説明されている。engine-guideはGodot（C#またはGDScript）、Bevy、Babylon.js、three.js、HTMLの選択やプロジェクト設計、ヘッドレスでの画像・動画キャプチャ方法と注意点を案内する。asset-genはGPT-Image-2.6による画像・スプライト生成、godogen_assetsによるローカルの3D・音声素材生成、Blenderでの厳密な3D制作、その他の有料APIを扱う。生成機能や効果はREADMEの説明に基づく。

## 目的・背景

- READMEによると、Godogenはエージェントの計画、作業確認、完了判定を担わず、エージェントが短時間で組み立てにくいエンジンの注意点、キャプチャ手順、素材生成ツールなどの部品を提供する。

## 依存関係

- 導入にはNode.jsが必要。README記載の素材生成手段には、用途に応じたAPIキー（OPENAI_API_KEY、XAI_API_KEY、GEMINI_API_KEYまたはGOOGLE_API_KEY、TRIPO_API_KEY）や、ローカルでの3D・効果音・音声生成向けNVIDIA GPUがある。利用するエンジンと素材に応じてエージェントが必要なものを導入するとREADMEは説明している。

## 実行条件

- READMEはClaude Code、Codex、Antigravityを対象としている。Node.jsが必要で、無料のローカル3D・音声生成にはNVIDIA GPUが必要と記載されている。有料生成のAPIキー要件は利用するサービスによる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- プロジェクトフォルダで `npx skills add htdt/godogen` を実行し、skills CLIで利用するエージェントを選ぶ。READMEによると、両スキルが `.agents/skills/` に配置され、Claude Code向けには `.claude/skills/` からリンクされる。プロジェクト内でエージェントを開き、作りたいものを説明する。Codexでは必要に応じて `$engine-guide` などでスキルを名前指定して読み込める。

## 変更履歴

- 2026-12-22: 初回登録
