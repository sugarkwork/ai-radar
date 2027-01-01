---
name: "Voyager"
genre: "agent-framework"
url: "https://github.com/MineDojo/Voyager"
repo: "MineDojo/Voyager"
license: "MIT"
stars: 7404
language: "JavaScript"
created: "2023-05-25"
updated: "2024-04-03"
forks: 712
open_issues: 9
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 5270
archived: false
flags: ["unverified"]
risk_notes: "GPT-4を使うにはOpenAI APIキーが必要です。MinecraftインスタンスとFabric modsの導入も必要です。READMEはPython 3.9以上、Node.js 16.13.0以上、およびUbuntu 20.04・Windows 11・macOSでのテストを記載しています。実験上の比較結果はREADME記載の著者報告であり、ここでは独立検証していません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/cutetoxicguy/status/2137798269463933316"]
fetched_at: "2027-01-01T02:18:24.413680+00:00"
---

# Voyager

## 出来ること

- MinecraftでGPT-4を使うエージェントを動かし、自動カリキュラムによる探索、実行可能コードのスキルライブラリへの保存・検索、環境フィードバックや実行エラーを使った反復的なコード改善を行う構成です。READMEは、獲得したスキルを別のMinecraftワールドで利用できることや、実験でのアイテム獲得数・移動距離・技術ツリー進行速度の比較結果も報告しています。これらはREADMEの記述であり、独立実測ではありません。

## 目的・背景

- READMEでは、Minecraft内を継続的に探索してスキルを獲得・再利用し、新しい発見につなげるLLM搭載エージェントとして紹介されています。コードベースは研究目的とされています。

## 依存関係

- Python依存関係に加え、Node.jsパッケージ、Minecraft、Fabric modsが必要です。GPT-4利用にはOpenAI APIキーが必要です。Azure Loginを使う例ではMinecraftインスタンス用の認証設定も示されています。

## 実行条件

- Python 3.9以上、Node.js 16.13.0以上。READMEはUbuntu 20.04、Windows 11、macOSでテストしたと記載しています。Minecraftインスタンスと対応するFabric modsを設定してください。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順に従い、リポジトリをcloneして`pip install -e .`を実行し、記載されたNode.jsパッケージとFabric modsを導入します。Minecraftインスタンスを設定し、Pythonから`Voyager(azure_login=..., openai_api_key=...)`を作成して`voyager.learn()`を呼び出します。チェックポイント再開には`ckpt_dir`と`resume=True`を設定します。既存スキルを使う場合は`skill_library_dir`を指定し、`decompose_task()`でタスクを分解して`inference()`を実行します。

## 変更履歴

- 2027-01-01: 初回登録
