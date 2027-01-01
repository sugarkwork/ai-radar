---
name: "CPAMP (CPA Manager Plus)"
genre: "model-serving"
url: "https://github.com/cpamp-hq/cpamp"
repo: "cpamp-hq/cpamp"
license: "MIT"
stars: 4183
language: "Go"
created: "2026-05-17"
updated: "2027-01-01"
forks: 483
open_issues: 31
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 121134
archived: false
flags: ["unverified"]
risk_notes: "投稿はCodexアカウントの定期巡回、クォータ枯渇時の自動無効化とリセット後の復帰を述べているが、添付READMEの確認範囲ではこの具体的な挙動を照合できない。投稿者の説明として扱う。READMEはv2を主な基準とし、CPA v8との構成やDocker・Linux・macOS・Windowsの対応を記載している。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/ruyi3699/status/2126287924438122647"]
fetched_at: "2027-01-01T10:40:24.311181+00:00"
---

# CPAMP (CPA Manager Plus)

## 出来ること

- CPA / CLIProxyAPI v8ゲートウェイのリクエストをSQLiteに記録し、アカウント・キー・トレース・レイテンシ等で検索、失敗情報をredacted形式で確認できる。トークン種別ごとの費用・使用量分析、クォータ状況やプロバイダーのヘルス監視、クライアントAPIキー管理もREADMEに記載されている。プロンプト本文は保存しないとREADMEは説明する。

## 目的・背景

- READMEは、CPAがモデル通信をルーティングし、CPAMPがゲートウェイの可視化、運用、障害対応を担う構成としている。セルフホスト環境でリクエスト状況や費用、クォータ、プロバイダー状態を把握する用途。

## 依存関係

- README記載の主な連携先はCPA / CLIProxyAPI v8。費用算出はmodels.devを優先し、LiteLLM、OpenRouter、ローカル設定も利用可能と説明されている。

## 実行条件

- READMEはv2について、DockerのほかLinux・macOS・Windows向けの提供を掲げる。Full Modeは単一スタック構成で、管理対象CPA v8を含める構成と含めない構成がある。Panel LiteはCPA上でmanagement.htmlを提供する方式。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick StartではDockerによるv2単一イメージ構成を推奨している。README抜粋には具体的な起動コマンドが含まれていないため、ここではコマンドを記載しない。

## 変更履歴

- 2027-01-01: 初回登録
