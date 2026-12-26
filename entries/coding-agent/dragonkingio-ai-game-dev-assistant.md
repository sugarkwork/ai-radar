---
name: "AI Game Dev Assistant"
genre: "coding-agent"
url: "https://github.com/DragonKingIO/ai-game-dev-assistant"
repo: "DragonKingIO/ai-game-dev-assistant"
license: "MIT"
stars: 18
language: "Python"
created: "2026-12-11"
updated: "2026-12-20"
forks: 0
open_issues: 0
commits_30d: 13
commit_cadence: "weekly"
commits_90d: 13
size_kb: 279031
archived: false
flags: ["unverified"]
risk_notes: "READMEにある制作例・ベンチマーク結果は作者の報告です。独立した再現確認はしていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2133094785535860875"]
fetched_at: "2026-12-26T04:46:02.871090+00:00"
---

# AI Game Dev Assistant

## 出来ること

- 公式READMEによると、AIコーディングエージェント向けのAgent SkillとPython CLIを提供し、ローカルでのゲーム開発やGoogle Colab上のCPU/GPUジョブを扱います。READMEにはUnreal Engine 5のC++コンパイル、Godotのエクスポート、Cocos Webランタイムのビルド、LayaAirのエクスポート、Three.js・Babylon.js・PhaserのWebGL操作確認などが記載されています。Blenderでのレンダリングやキャラクターのリグ・モーションリターゲットも用途として挙げられています。

## 目的・背景

- ゲームエンジンをまたいだ開発・テスト作業を、ファイルの読み書きとコマンド実行ができるAIコーディングエージェントから進めるためのツールです。MCPは任意とREADMEに記載されています。

## 依存関係

- README冒頭ではPython CLIと、ファイルを読み書きしてコマンドを実行できるエージェントへの対応が説明されています。個別の依存パッケージは確認できたREADMEの範囲では特定できません。

## 実行条件

- READMEにはローカル実行とGoogle ColabのCPU/GPUジョブが記載されています。クラウドGPUの選択例では、既存の監督下Colabワークスペースを使う手順が説明されています。必要なアカウント、各機能の詳細な依存関係や最小環境は、確認できたREADMEの範囲では特定できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従い、対応するAIコーディングエージェントでSkillを利用します。クラウドGPUの事前測定例では、既存の監督下Colabワークスペース内で `workspace-benchmark` を実行し、`workspace-plan --hardware auto` で直近7日間の条件が合う測定を比較します。READMEは `workspace-start` で同じ順位付けに基づくGPUを要求できると説明しています。

## 変更履歴

- 2026-12-26: 初回登録
