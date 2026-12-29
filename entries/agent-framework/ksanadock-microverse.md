---
name: "Microverse"
genre: "agent-framework"
url: "https://github.com/KsanaDock/Microverse"
repo: "KsanaDock/Microverse"
license: "MIT"
stars: 2534
language: "GDScript"
created: "2025-10-09"
updated: "2026-04-10"
forks: 405
open_issues: 12
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 8431
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/cutetoxicguy/status/2137518947591438427"]
fetched_at: "2026-12-29T04:04:43.921377+00:00"
---

# Microverse

## 出来ること

- READMEでは、Godot上で複数のAIキャラクターが移動・交流し、個別の性格や背景に沿って応答するサンドボックスとして説明されている。作者の説明による機能には、複数人・個別の対話、会話履歴の確認、JSON形式のローカル記憶、タスクの作成・割り当て・進捗追跡が含まれる。

## 目的・背景

- READMEによると、Godot 4で動作する多エージェントAIソーシャルシミュレーションの初期デモを、開発者や愛好家の学習・参考用に公開している。READMEは、公開中のオープンソース版が2025年6月の初版デモであり、Steam版は別途公開予定と説明している。

## 依存関係

- READMEに記載された技術要素はGodot 4.3以降、GDScript、AIサービスへのREST API呼び出し、JSON形式のローカル保存。対話機能にはAIサービスの有効なAPIキーが必要と記載されている。

## 実行条件

- README記載の開発環境はGodot 4.3以降。Windows 10/11、macOS 10.15以降、各種Linux、Android 6.0以降を対応プラットフォームとして挙げ、Androidには追加のプラットフォーム設定が必要としている。安定したインターネット接続とAIサービスのAPIキーが対話機能に必要。これらはREADME上の案内で、個別環境での動作確認は未実施。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: `git clone https://github.com/KsanaDock/Microverse.git`で取得し、Godotエディターからリポジトリ内の`project.godot`をインポートして実行する。ゲーム内でEscから設定を開き、AIサービス提供者とAPIキーを設定する。開始後はマップを選択し、WASDで移動、Tで会話を開始、Lで終了する。

## 変更履歴

- 2026-12-29: 初回登録
