---
name: "Meshy 3D Agent"
genre: "agent-framework"
url: "https://github.com/meshy-dev/meshy-3d-agent"
repo: "meshy-dev/meshy-3d-agent"
license: "MIT"
stars: 187
language: "JavaScript"
created: "2026-03-17"
updated: "2026-12-31"
forks: 49
open_issues: 7
commits_30d: 51
commit_cadence: "daily"
commits_90d: 90
size_kb: 1177
archived: false
flags: ["unverified"]
risk_notes: "生成・ダウンロード可能な内容はMeshyのプランとクレジットに依存する。Freeプランでのモデルファイルのダウンロードには、有料プランまたは追加ダウンロードが必要となる場合がある。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/CY160909/status/2125901303888990247"]
fetched_at: "2026-12-31T10:10:15.224071+00:00"
---

# Meshy 3D Agent

## 出来ること

- READMEによると、付属スキルはMeshy CLIとMeshy v2 APIを使い、テキスト・画像からの3D生成、テクスチャ、リメッシュ、変換、サイズ調整、UV、リギング、アニメーション、および3Dプリント用モデルの作成・分析・修復を扱う。Meshyのホスト型MCPツールが利用可能なセッションでは、対応する処理をツールで実行し、残りをCLIで行う。

## 目的・背景

- デジタルアセットの作成と3Dプリント準備をエージェントから行うためのスキル集。READMEは、各スキルが手順と参照情報であり、実行用スクリプトを同梱しないと説明している。

## 依存関係

- Meshy CLI 1.x（1.2.0以降）、npm、およびMeshy v2 APIを使用する。生成にはMeshyアカウントと利用可能なクレジットが必要。ホスト型MCPツールは任意で、利用にはホスト側での接続が必要。Creative Labのプリント製品にはAPIキーが必要とREADMEに記載されている。

## 実行条件

- README記載のCLI手順は `npm install -g meshy-cli@1`、`meshy --version`、`meshy auth login`。ブラウザーでのログイン承認が必要で、SSH・CI・コンテナでは表示されたリンクを別端末で開く。CLIがない場合などはスキルがインストールを試みる。ローカルでのOBJ再スケールや3MFのスライサー起動はアカウント不要とREADMEに記載。ホスト discovery とブラウザー操作について、READMEは実ホストでのスモークテストが必要としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対応エージェントにREADME記載のインストール依頼文を渡すか、CLIを手動でインストールして `meshy auth login` を実行する。ログインをブラウザーで承認後、希望するアセットや処理を自然文で依頼する。スキルのインストール先はホストにより異なるため、READMEの各ホスト向け手順を参照する。

## 変更履歴

- 2026-12-31: 初回登録
