---
name: "NPCTalk"
genre: "coding-agent"
url: "https://github.com/christos-antono/NPCTalk"
repo: "christos-antono/NPCTalk"
license: "MIT"
stars: 237
language: "Python"
created: "2026-10-15"
updated: "2026-11-12"
forks: 22
open_issues: 3
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 8
size_kb: 271
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2133079684401283539"]
fetched_at: "2026-12-26T04:50:33.716456+00:00"
---

# NPCTalk

## 出来ること

- READMEでは、プレイヤーの音声を文字起こしし、NPCのペルソナや周辺状況を使って短い返答を生成し、Fish Audioの音声サーバーでNPCの声として再生し、ゲーム側のアクションも呼び出す構成を説明しています。ゲーム側に必要な接続点として、話しかけられたNPCの特定、関連するシーン情報の取得、NPC位置での音声再生、ゲームが対応するアクションの実行を挙げています。GTA Vの例と、他ゲームへ接続を作るためのcoding-agent用スキルを含みます。

## 目的・背景

- ゲーム内NPCとの音声対話を、coding agentがゲームごとの接続部分を実装して組み立てられるようにするツールキットです。READMEはGTA Vを最初の実装例として示し、各ゲームで必要な接続点と構築ループをスキルに記載しています。

## 依存関係

- README記載の基本要件はGit、Python 3.10以降、uv、ffmpegです。音声サーバーにModal、音声認識などにfal、NPCの台詞生成にOpenAI互換LLM、アクションにTypeSafeを使う構成が説明されています。GTA V例にはWindows、.NET SDK 8以降、ゲームが必要です。サービスやエンジンの選択によって構成は変わります。

## 実行条件

- READMEの導入手順はClaude Code、Codex、Gemini CLI、VS Code/Copilot、Cursor、OpenCode向けの方法と、skillsだけを追加する方法を案内しています。サービス利用にはREADME記載の環境変数やアカウント設定が必要です。READMEはGTA V例をWindows向けとしています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの構築ループは、(1)ゲームのバージョンやコード実行方法を調査、(2)音声・LLM・音声認識・アクションのエンジンを選定、(3)ゲーム外で音声サーバーを立ててnpctalk sayで確認、(4)利用権のある録音から音声参照を用意、(5)まずテキスト入力で1人のNPCに返答させるための4つの接続点を実装、(6)音声入力、(7)ペルソナとシーン情報、(8)アクション、(9)ゲーム内で各段階の時間を記録して確認、の順です。これはREADMEに記載された手順で、個別環境での再現性は確認していません。

## 変更履歴

- 2026-12-26: 初回登録
