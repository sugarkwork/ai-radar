---
name: "DBV Unreal AI"
genre: "agent-framework"
url: "https://github.com/davidbuenov/dbv-unreal-ai"
repo: "davidbuenov/dbv-unreal-ai"
license: "MIT"
stars: 4
language: "JavaScript"
created: "2026-10-24"
updated: "2026-12-17"
forks: 1
open_issues: 0
commits_30d: 94
commit_cadence: "daily"
commits_90d: 100
size_kb: 80591
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿はTripo APIの18機能統合と、Tripo生成衣装をMetaHumanに着せる機能を主張していますが、提供されたREADME部分ではこれらを確認できません。READMEの該当記述が提示されていないため、明示的な矛盾とは判定できません。 元投稿にある「Tripo APIの18機能統合」「Tripo生成衣装をMetaHumanに着せる」機能は、提供されたREADME部分では確認できません。READMEの該当箇所が提示されていないため、これらの機能は未確認です。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/xueyu1125/status/2131732407040823400"]
fetched_at: "2026-12-27T11:18:00.963752+00:00"
---

# DBV Unreal AI

## 出来ること

- READMEでは、開いているUnreal EngineプロジェクトにAIを接続し、必要に応じてプロジェクトを準備して、Tripoで3Dモデル、World Labs Marbleで3Dの世界を生成し、ローカルライブラリに保存してエディタへ取り込めると説明されています。

## 目的・背景

- Unreal EngineプロジェクトとローカルまたはクラウドのAIをつなぐ、ネイティブデスクトップのコパイロットとして紹介されています。

## 依存関係

- README記載の構成はRust、Tauri v2、HTML/CSS/JavaScript（バンドラーなし）、Unreal Engine 5.9および5.8.4（MCP + Python + C++）です。TripoとWorld Labsのキーは3Dモデルや世界の生成時に任意で必要です。

## 実行条件

- Windows 10/11、macOS（IntelおよびApple Silicon）、Linux向けの配布形態がREADMEに記載されています。Unreal Engine 5.9または5.8.4が必要です。会話機能を使う場合はローカルAI、APIキーを使うAI、または対応するサブスクリプションを利用できます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEでは、WindowsはMicrosoft Store、macOSとLinuxはGitHub Releasesからインストーラーを入手する手順を案内しています。インストール後、Unreal Engine 5.9または5.8.4のプロジェクトを用意し、必要に応じてAI接続を設定します。

## 変更履歴

- 2026-12-27: 初回登録
