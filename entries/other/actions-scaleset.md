---
name: "GitHub Actions Runner Scale Set Client"
genre: "other"
url: "https://github.com/actions/scaleset"
repo: "actions/scaleset"
license: "MIT"
stars: 249
language: "Go"
created: "2025-10-29"
updated: "2026-12-17"
forks: 59
open_issues: 16
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 13
size_kb: 424
archived: false
flags: ["unverified"]
risk_notes: "READMEは途中までの取得内容。対象リポジトリの実装、READMEに記載された機能の実用性や再現性、投稿にあるWindfarmの構成・料金・起動時間・割引・キャッシュ性能は確認していない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/KOF97AI/status/2135763958837706820"]
fetched_at: "2026-12-24T04:45:18.041375+00:00"
---

# GitHub Actions Runner Scale Set Client

## 出来ること

- Runner Scale Set API用のGoクライアント。Scale Setの作成・更新・削除、JIT Runner設定の生成、メッセージセッション管理を提供するとREADMEにある。独自の自動スケーリング構築を想定し、Kubernetesやactions-runner-controller全体の導入は必須ではない。

## 目的・背景

- GitHub Actionsのworkflow需要に合わせてself-hosted runnerをスケールするためのクライアント。READMEでは、Scale SetのクライアントがAPIをポーリングし、必要なRunner数をもとにRunnerを起動・維持する流れを説明している。各Runnerは既定で1ジョブを実行後に削除される。

## 依存関係

- READMEの取得範囲では、ビルド時・実行時の依存パッケージやバージョン要件は確認できない。

## 実行条件

- Goクライアント。認証にはGitHub App（推奨）、カスタムJWT署名プロバイダー、またはPATを利用できるとREADMEにある。GitHub Enterprise Serverは接続先URLを指定して利用可能と記載されている。具体的なGoバージョン等は取得範囲で確認できない。Public Previewで、APIは安定している一方、インターフェースや例は変更される可能性があるとREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入例は `go get github.com/actions/scaleset@latest`。クライアントを作成してScale Setを作り、メッセージセッションを開始してスケーリングイベントをポーリングする。需要数の判断には個別メッセージ数ではなく `statistics.TotalAssignedJobs` を使い、JIT設定を生成してRunnerを起動する。処理後はメッセージを削除して確認応答する。

## 変更履歴

- 2026-12-24: 初回登録
