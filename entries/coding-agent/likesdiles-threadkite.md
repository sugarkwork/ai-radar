---
name: "ThreadKite"
genre: "coding-agent"
url: "https://github.com/likesdiles/ThreadKite"
repo: "likesdiles/ThreadKite"
license: "Apache-2.0"
stars: 3
language: "Go"
created: "2026-12-26"
updated: "2026-12-26"
forks: 0
open_issues: 0
commits_30d: 22
commit_cadence: "daily"
commits_90d: 22
size_kb: 8168
archived: false
flags: ["unverified"]
risk_notes: "README本文の提供範囲は「从源码在服务器启动」の途中で終わっており、残りの手順や末尾の記載は確認できていない。READMEの機能・条件は作者による説明であり、独立した実機検証ではない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/KOF97AI/status/2136975653060923900"]
fetched_at: "2026-12-27T04:29:11.493379+00:00"
---

# ThreadKite

## 出来ること

- 公式READMEによると、ThreadKiteは自ホスト型Codexリモートワークベンチ。Windows、macOS、LinuxでCodexを動かし、ブラウザーやAndroidクライアントから既存セッションの継続、承認、質問への回答、ファイル転送、開発ポートのプレビューを行う。モデルリクエストは作業用PCのCodexから送信されるとREADMEは説明している。

## 目的・背景

- PCから離れている間も、スマートフォンや別の端末からCodexの作業を続けるためのツールとして説明されている。READMEには、ChatGPT公式アカウント、OpenAI API Key、Codex互換の第三者API中継をPC側で利用できるとある。

## 依存関係

- READMEの導入説明では、Windows/Linux/macOSのクライアント側でCodex CLIまたは対応するCodex環境を使う。ソースから自ホスト中継を構築する場合、Docker、Docker Compose v2、OpenSSLが必要で、初回ビルドにはビルド依存関係の取得も必要とされる。Macのワンクリック配備にはDockerを利用できるLinuxサーバー、ドメイン/DNS設定、SSH接続が必要。

## 実行条件

- README記載の対応条件は、Windows 10/11、macOS 13以降（Apple Silicon）、Linux x64/ARM64、Android 9以降。ブラウザーからの利用にも対応すると記載されている。外部ネットワークから使う場合は、自ホスト中継用のLinuxサーバーとドメインを用意し、説明された構成ではTCP 80/443を開放する。招待リンクは5分間有効で1回限りとREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- WindowsはCodex CLIを導入して対話できることを確認し、配布ZIPを展開、`codex --version`を確認して`install-windows.ps1`を実行する。macOSは配布物を展開して`Install.command`を実行し、アプリでプロジェクトと接続方式を選ぶ。LinuxはCodex CLIを設定して`./install-linux.sh`を実行する。導入後、PCでプロジェクトを認可して一回限りの招待を生成し、接続するブラウザーまたはAndroidアプリで招待リンクを開いてペアリングする。外部ネットワーク利用のサーバー構築はREADME掲載の自ホスト中継手順を参照。

## 変更履歴

- 2026-12-27: 初回登録
