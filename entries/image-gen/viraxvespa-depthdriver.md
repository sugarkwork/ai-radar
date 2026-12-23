---
name: "DepthDriver"
genre: "image-gen"
url: "https://github.com/ViraXVespa/DepthDriver"
repo: "ViraXVespa/DepthDriver"
flags: ["unverified"]
risk_notes: "READMEではローカルGPUによる生成の本番実証は進行中と明記。投稿の説明から全素材のローカル生成が実証済みとは判断できない。実用性・再現性は未確認。"
stars: 0
forks: 0
open_issues: 193
size_kb: 27015
language: "Python"
created: "2026-12-05"
updated: "2026-12-23"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/cutetoxicguy/status/2133932799199731923"]
fetched_at: "2026-12-23T10:48:03.815591+00:00"
---

# DepthDriver

## 出来ること

- READMEによると、キャラクターやアイテムの属性と画像・3Dモデル・動画・音声を関連付けて管理する。保存済みComfyUIワークフローへの入力、実行キューへの投入、結果の整理、候補の承認を扱う。練習モードではプレースホルダーを使う。

## 目的・背景

- 作者は、ゲーム素材のスタイル管理、レビュー、書き出しをローカル環境でまとめて行うために開発していると説明する。エージェントのツールを使う経路とローカルGPUで生成する経路があり、作者は後者の本番生成を未実証としている。

## 依存関係

- READMEはPython 3.11以上を表示し、Studio用にpip install -e ".[studio]"を案内する。ローカル生成にはGPU、モデル、保存済みComfyUIワークフローを使用する。具体的な依存パッケージ一覧は添付READMEでは確認できない。

## 実行条件

- READMEでは同じWi-Fi上のスマートフォンからレビューできると説明する。練習モードはモデル生成を行わない。ローカル生成用GPUの必要VRAMや対応OSの詳細は添付READMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の手順。
1. git clone https://github.com/ViraXVespa/DepthDriver
2. cd DepthDriver
3. pip install -e ".[studio]"
4. cd path/to/your-game
5. dd init --name "My Game"
6. dd setup
7. dd check

インストール不要の練習画面は https://viraxvespa.github.io/DepthDriver/demo/ と案内されている。

## 変更履歴

- 2026-12-23: 初回登録
