---
name: "Neu"
genre: "coding-agent"
url: "https://github.com/elowbe/neu"
repo: "elowbe/neu"
license: "MIT"
stars: 15
language: "Java"
created: "2026-12-20"
updated: "2026-12-31"
forks: 2
open_issues: 0
commits_30d: 24
commit_cadence: "daily"
commits_90d: 24
size_kb: 4750
archived: false
flags: ["unverified"]
risk_notes: "グラフはファイルの読み書き、コマンド実行、ネットワークアクセスが可能。信頼できるグラフのみ開くこと。投稿者が述べるv1.1.0固有の機能・実演内容は、添付READMEでは個別に確認できない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/dhonglangll/status/2138887823591965067"]
fetched_at: "2027-01-01T10:27:06.621548+00:00"
---

# Neu

## 出来ること

- ノードグラフを作成・実行し、画像・音声・動画の編集、シェーダー適用、3Dモデルのプレビュー、ファイル処理、API呼び出し、アプリやゲームの構築ができる。ComfyUIワークフローをノードとして読み込める。任意のAIアシスタントはローカルまたはクラウドモデルにグラフの説明・編集を依頼でき、サブエージェントへの委任や推定コストの確認にも対応するとREADMEに記載。

## 目的・背景

- ノードグラフでプログラムを構築する統合開発環境。各ノードが処理を行い、接続線が処理間のデータを渡す。

## 依存関係

- 配布ZIPにはJavaが含まれる。ソースからビルドする場合はJDK 21とMaven 3.9が必要。全テストの実行にはPATH上のFFmpeg（libx264付き）とffprobeが必要。AIアシスタントは任意で、AnthropicまたはOpenAI向けにインストール済みCLIツールとサインインを利用する。

## 実行条件

- README記載の配布ZIPはmacOS Apple silicon、macOS Intel、Windows x64、Linux x64向け。エディターとローカルグラフはアカウントやAPIキーなしでオフライン利用できるが、一部ノードはオンラインサービス、モデルのダウンロード、追加ソフトウェアを必要とする。Mac版は公証なし、Windows版は署名なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 利用環境向けのZIPを最新安定版リリースから取得し、書き込み可能な専用フォルダーへ展開して起動する。Windows x64は `Neu/Neu.exe`、Linux x64は `Neu/bin/Neu`、macOSは `Neu.app` を開く。プロジェクトはアプリの展開先とは別に保管する。

## 変更履歴

- 2027-01-01: 初回登録
