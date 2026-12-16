---
name: "LoopForge"
genre: "agent-framework"
url: "https://github.com/Tencent/LoopForge"
repo: "Tencent/LoopForge"
license: "unknown"
stars: 6760
language: "Go"
created: "2026-07-28"
updated: "2026-12-16"
forks: 966
open_issues: 655
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 142220
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/GitTrend0x/status/2121762627445473534"]
fetched_at: "2026-12-16T18:47:57.389017+00:00"
---

# LoopForge

## 出来ること

- 公式READMEによると、LoopForgeはセルフホスト型のコーディングエージェント用ワークスペースです。チャット経由でMain Botに依頼する方法と、Agent・Script・Human-gate・sub-LOOPのノードを順に実行する再利用可能なLOOPの方法があります。READMEは、Dockerサンドボックス、プロジェクト内の役割への委譲、状態・ログ・成果物の確認、一時停止・再試行・承認ゲートなどを説明しています。これらは公式READMEの機能説明であり、独立した動作検証ではありません。

## 目的・背景

- 公式READMEは、コーディングエージェントの作業手順や確認が実行ごとに変わりうることを課題として挙げ、同じ段階やチェックを繰り返せるLOOP、役割分担、人による承認を備えたソフトウェア開発ワークスペースとして説明しています。

## 依存関係

- READMEのQuick startではGitを事前にインストールし、インストーラーがDocker、Compose、Python 3、curlを確認するとしています。パッケージとイメージの取得にはインターネット接続が必要です。ホスト側のGoとNode.jsは不要と記載されています。

## 実行条件

- READMEにはLinux、macOS向けの導入上の説明があります。macOSでは動作するPython 3とDocker Desktopが必要です。Composeプラグインはx86_64/arm64対応と記載されています。起動後はモデルAPIキーとGitHub認証を設定します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startに記載された手順です。
```bash
git clone https://github.com/Tencent/LoopForge.git
cd LoopForge
./start.sh
```
起動後、インストーラーが表示するアドレスを開いてアカウントを作成します。最初のアカウントが管理者になります。

## 変更履歴

- 2026-12-16: 初回登録
