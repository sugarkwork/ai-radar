---
name: "REVA"
genre: "coding-agent"
url: "https://github.com/EynaExp/reva"
flags: ["unverified"]
risk_notes: "添付READMEは途中で切れているため、元投稿が挙げたNode.js 22.13以上の要否は確認できない。READMEに記載されたサンドボックスの分離効果や分析結果の正確性は独立検証していない。"
repo: "EynaExp/reva"
stars: 234
forks: 38
open_issues: 0
size_kb: 28007
language: "JavaScript"
created: "2026-12-24"
updated: "2026-12-29"
archived: false
license: "MIT"
commits_30d: 42
commits_90d: 42
commit_cadence: "daily"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/KOF97AI/status/2137890207924142163"]
fetched_at: "2026-12-29T23:50:11.133918+00:00"
---

# REVA

## 出来ること

- 作者によると、ELF、PE、Mach-O、APK、WebAssembly、ファームウェア、GGUFなどを分析できる。REA MCPとleanreaのツールを使い、逆コンパイル、相互参照や文字列の検索、エントロピー表示などを行う。発見事項をMITRE ATT&CK Enterpriseの技術に対応付け、JSON・Markdown・SARIFで出力できる。

## 目的・背景

- AI分析者とリバースエンジニアリング用ツールをまとめたセルフホスト型ワークベンチ。READMEでは、セッションごとにDockerサンドボックスとMCPコンテナを作成し、サンドボックスは既定でネットワークとホストのマウントを持たないと説明している。

## 依存関係

- クイックスタートにはDocker、Compose v2.17以上、Bashが必要。対話型AI分析者を有効にするにはAIプロバイダーの追加が必要で、未設定でもローカルのREA分析と決定的なツールルーティングは動作するとREADMEに記載されている。

## 実行条件

- セルフホストで利用する。サンドボックス内のコマンド実行ツールはオプトイン。READMEにはローカル管理者アカウントでのサインイン手順がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの公開リポジトリ向けクイックスタートでinstall.shを使って導入し、管理者としてサインインする。対話型分析を使う場合は管理画面の「AI models」でプロバイダーを追加し、対象ファイルをアップロードする。インストールスクリプトの内容と実際の動作は未確認。

## 変更履歴

- 2026-12-30: 初回登録
