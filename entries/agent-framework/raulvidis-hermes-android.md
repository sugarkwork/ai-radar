---
name: "hermes-android"
genre: "agent-framework"
url: "https://github.com/raulvidis/hermes-android"
repo: "raulvidis/hermes-android"
license: "MIT"
stars: 519
language: "Python"
created: "2026-03-14"
updated: "2026-12-20"
forks: 94
open_issues: 8
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 20
size_kb: 1697
archived: false
flags: ["unverified"]
risk_notes: "添付READMEは「Permissions」節の途中で終わっているため、後半の記載は確認できていない。依存関係や詳細な実行条件も、確認できた範囲を超えて補っていない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/GitTrend0x/status/2137760617335328936"]
fetched_at: "2027-01-01T09:28:38.240532+00:00"
---

# hermes-android

## 出来ること

- READMEでは、Hermes AgentからAndroid端末を操作する42個のツールを案内している。画面の読み取り・撮影、タップ、スワイプ、文字入力、アプリ起動、通知やアクセシビリティイベントの取得、画面録画、マイク録音、位置情報取得、SMS送信、通話などを含む。Android側のブリッジアプリはWebSocketでHermesサーバーへ接続し、サーバー側のツールセットがHTTPで利用する構成。

## 目的・背景

- Hermes AgentにAndroid端末の操作機能を追加するプロジェクト。READMEによると、端末側からサーバーへ接続するため、NAT環境でもポートフォワーディングやVPNを使わずに接続できる。

## 依存関係

- READMEはAndroidブリッジアプリとPythonツールセットを別コンポーネントとして説明している。Pythonコードはスタンドアロン開発・テスト用で、本番用コピーはhermes-agentリポジトリにあると記載。個別の依存パッケージ一覧は確認できていない。

## 実行条件

- Android端末にブリッジアプリを導入し、Accessibility Serviceを有効化してHermesサーバーへ接続する。画面録画、マイク、位置情報、連絡先、SMS、通話、通知関連の機能には、それぞれREADME記載の端末権限や設定が必要。READMEはHermes Agent v0.3.0以降へのプラグイン導入を案内している。AAOSでも利用できると記載されているが、SMS・通話・連絡先など一部機能には制限がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. README記載の手順でHermes Agentプラグインを導入する。2. Latest BuildからAPKを取得するか、Androidブリッジアプリをソースからビルドして端末へインストールする。3. 必要な端末権限と通知アクセスを設定する。4. アプリに表示されたペアリングコードをHermesへ伝え、Hermesが案内するサーバーアドレスをアプリに入力して接続する。

## 変更履歴

- 2027-01-01: 初回登録
