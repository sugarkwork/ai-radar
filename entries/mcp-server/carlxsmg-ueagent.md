---
name: "UEAgent"
genre: "mcp-server"
url: "https://github.com/CarlxsMG/UEAgent"
repo: "CarlxsMG/UEAgent"
license: "MIT"
stars: 11
language: "C++"
created: "2026-10-14"
updated: "2026-12-19"
forks: 2
open_issues: 1
commits_30d: 66
commit_cadence: "daily"
commits_90d: 100
size_kb: 28935
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能・安全性はリポジトリ作者の説明であり、独立した実機検証は未確認（unverified）。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2132445503665168419"]
fetched_at: "2026-12-26T17:36:28.906813+00:00"
---

# UEAgent

## 出来ること

- READMEによると、UEAgentはUnreal Engine 5.7/5.8エディタ内で動作するMCPサーバープラグインで、Streamable HTTP経由でMCPクライアントから利用する。Blueprintやグラフ、マテリアル、アニメーション、Niagara、Sequencer、UMG、オーディオなどを扱う1,500以上のツールを提供すると説明されている。既知のクラッシュ・フリーズ条件を事前に拒否し、変更後に状態を読み戻して、変更が保存されなかった場合などを失敗として報告するという。

## 目的・背景

- エディタの成功応答だけでは変更が実際に反映されたとは限らないため、変更前の条件確認と変更後の状態読み戻しで結果を確かめる設計。READMEの説明では、各ツール呼び出しは個別のUndoステップになり、読み取り専用に指定したコンテンツルートはツールから保存・名前変更・移動・削除できない。これらは作者の説明で、独立した実機検証は未確認。

## 依存関係

- READMEではプラグインがMCPサーバーをエディタ内で実行し、PythonやNodeの中継プロセスを必要としないとしている。MCPクライアントはStreamable HTTPに対応している必要がある。

## 実行条件

- README記載の対象はUnreal Engine 5.7または5.8。配布zipは対象エンジン版に応じて選び、プロジェクトのPluginsフォルダへ展開してプロジェクトを開く。MCPクライアントの接続設定を行い、エディタのサーバーURLに接続する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHub Releasesから利用するエンジン版に合うUEAgentのzipを取得し、プロジェクトの`Plugins/`へ展開する（またはソースからビルドする）。2. Unrealプロジェクトを開き、ステータスバーにMCPサーバーの稼働表示が出ることを確認する。3. ステータスメニューからクライアント接続設定を行うか、Streamable HTTP対応クライアントに接続する。4. クライアントからエディタ操作を依頼する。これはREADME掲載手順であり、実用・再現性は未確認。

## 変更履歴

- 2026-12-26: 初回登録
