---
name: "krea2-prompting"
genre: "prompt-design"
url: "https://github.com/rakshazi/krea2-prompting"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEでは作者が自身の実行環境で検証したと述べているが、独立した実機検証は未確認。X投稿のCC BY-SA 4.0という記述に対し、GitHub APIのライセンス情報はunknownで、README本文からライセンス条件を確認できない。 GitHub APIでライセンスを確認できていません。"
repo: "rakshazi/krea2-prompting"
stars: 189
forks: 15
open_issues: 0
size_kb: 5850
language: "Python"
created: "2026-10-18"
updated: "2026-11-30"
archived: false
commits_30d: 3
commits_90d: 16
commit_cadence: "monthly"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/mapte_fireball/status/2124512691876467129"]
fetched_at: "2026-12-27T04:01:59.321938+00:00"
---

# krea2-prompting

## 出来ること

- Krea 2 Turbo向けに、プロンプトの書き方、設定、ポーズブロック、スタイル名、失敗例をまとめたエージェント用Skill。READMEによると、ComfyUIの導入、モデル取得手順の案内、サーバー確認、プロンプト作成、画像レンダリングまでの流れも扱う。

## 目的・背景

- 作者は、同じチェックポイントとシードを使ってプロンプトの一要素ずつを比較し、出力に影響した表現や失敗した表現を記録したと説明している。これは作者の報告であり、独立検証の結果ではない。スタイル一覧は289件の名称で、289本の完成済みプロンプト集ではない。

## 依存関係

- READMEによると、スクリプトはPython標準ライブラリとPillowを使用し、ComfyUIサーバーとKrea 2関連ファイルを利用する。リポジトリにはモデルや重みは同梱されず、公開ファイルの取得先と配置先はインストール資料で案内するとしている。

## 実行条件

- READMEの例ではPython 3からscripts/render.pyを実行し、プロンプト、画像サイズ、シードを指定する。レンダリングには利用者側のComfyUIサーバーが必要。具体的なハードウェア要件はREADME本文では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に沿ってSkillをエージェントのskillsディレクトリへ配置し、必要なKrea 2関連ファイルを取得してComfyUIを起動する。サーバーのヘルスチェック後、例として `python3 scripts/render.py --prompt "A photograph of a diner counter at 2am ..." --size 928x1152 --seed 424242` を実行する。

## 変更履歴

- 2026-12-27: 初回登録
