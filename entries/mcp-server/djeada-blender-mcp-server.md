---
name: "Blender MCP Server"
genre: "mcp-server"
url: "https://github.com/djeada/blender-mcp-server"
repo: "djeada/blender-mcp-server"
license: "MIT"
stars: 47
language: "Python"
created: "2026-02-27"
updated: "2026-12-27"
forks: 15
open_issues: 10
commits_30d: 27
commit_cadence: "daily"
commits_90d: 38
size_kb: 41099
archived: false
flags: ["unverified"]
risk_notes: "デモや生成物の効果はREADMEの説明に基づくもので、独立した実機検証は確認していない。READMEには対応OS・クライアントの互換性表への案内はあるが、その詳細は今回の入力資料に含まれない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/cutetoxicguy/status/2138621207838708001"]
fetched_at: "2026-12-31T19:26:28.380360+00:00"
---

# Blender MCP Server

## 出来ること

- Blender上でモデリング、スカルプト、テクスチャ作成、リグ、アニメーション、ライティング、レンダリングを行うMCPサーバー。UV展開・検査、プロシージャル素材、PBRテクスチャセット、ベイク、キャラクターや車両のリグ、glTF・FBX・OBJの入出力、スプライトシートとエンジン向けJSONの生成などをREADMEが挙げる。RPGパックの例ではキャラクターごとにアニメーション付きGLB、スプライトシート、ポートレート、.blendを生成すると説明している。READMEはこれらをプロジェクトのデモ・機能として記載しており、独立した実機検証を示すものではない。

## 目的・背景

- AIアシスタントがユーザー自身のBlenderを操作して3D素材を作れるようにするMCPサーバー。READMEによると、難しい工程向けのレビュー済みレシピ83件と、作業を計画するオフラインガイドを備える。保存プロジェクトで素材やテンプレートを共有し、素材変更時にそれを使うアセットだけを再生成するワークフローも説明されている。

## 依存関係

- READMEの導入手順はPython 3.10以上とBlender 3.6以上を要求する。セットアップスクリプトで仮想環境とBlenderアドオンを導入し、起動時にClaude、Codex、またはBlender単体向けのnoneを指定する。Godotでデモゲームを実行する例もあるが、基本サーバーの必須依存関係とはREADMEから確認できない。

## 実行条件

- READMEはリポジトリのルートからセットアップ・起動する手順を示し、WindowsではPowerShellスクリプトを使うよう案内する。アドオンはloopbackで待ち受け、各リクエストをプライベートトークンで認証すると説明。ポリシーファイルでコマンド、パス、ネットワーク、実行予算を制限でき、headless Blenderは明示的なopt-inが必要。PythonスクリプトはBlenderプロセスの権限で実行されるため、信頼できるコードだけを有効にするようREADMEが注意している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得してルートで `./scripts/setup.sh`、続けて `./scripts/start.sh claude` を実行する。Windowsでは `.scripts\windows.ps1 Setup` と `.scripts\windows.ps1 Start` を使う。3D ViewportのNパネルにあるMCP欄でブリッジの待受を確認し、クライアントから作成内容を依頼する。READMEの例は、銅色の面取りキューブを暗い平面に置き、カメラと暖色キーライトを設定してプレビューをレンダリングし、新しい.blendファイルに保存する手順。

## 変更履歴

- 2026-12-31: 初回登録
