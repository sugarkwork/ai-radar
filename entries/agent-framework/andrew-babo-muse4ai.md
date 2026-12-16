---
name: "Muse4AI"
genre: "agent-framework"
url: "https://github.com/andrew-babo/muse4ai"
repo: "andrew-babo/muse4ai"
license: "MIT"
stars: 2693
language: "TypeScript"
created: "2026-11-03"
updated: "2026-12-15"
forks: 151
open_issues: 10
commits_30d: 28
commit_cadence: "daily"
commits_90d: 57
size_kb: 45627
archived: false
flags: ["unverified"]
risk_notes: "READMEによると2.0はパブリックベータで、Linux版は実験的、商用利用不可。Windowsインストーラーは署名なし。実用性・再現性は未確認。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/Yj0029/status/2132792803377938923"]
fetched_at: "2026-12-16T15:12:09.678783+00:00"
---

# Muse4AI

## 出来ること

- READMEでは、Muse4AIをMuseアカウント上で動く名前付きAI従業員のプロフィール・タスク管理用デスクトップアプリと説明している。各従業員は独自のidentity、memory、skillsを持ち、MCP、REST、CLI経由でタスクを割り当てられる。思考を行うのはMuseであり、独立したAIモデルではない。これらはREADMEの説明で、独立した実機検証はしていない。

## 目的・背景

- READMEは「One founder. An entire AI workforce.」を掲げ、複数のMuseアカウントを名前付きの従業員として管理し、タスクにコードを付けて回答やファイルをローカルに保存する用途を説明している。

## 依存関係

- READMEによると、各従業員は利用者自身のMuseアカウントを使い、Museが生成処理を担う。外部エージェントとはMCP、REST、またはCLIで接続する。個別のソフトウェア依存関係はREADMEの提示部分から確認できない。

## 実行条件

- README記載の条件はWindows 10/11、または実験的なLinux x64。Museアカウントが必要。Windowsはダウンロードページからインストーラーを実行し、Linuxは同ページのtar.gzを使う手順が案内されている。READMEは商用利用不可としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick start: 1) Windows 10/11ではダウンロードページからインストーラーを実行する。Linux x64では実験版tar.gzを使用する。2) アプリの「Accounts → Add account」からMuseにサインインする。3) 「Employees → Create employee」でアカウントを選び、従業員を作成する。4) 「Settings → API & agent」でMCP接続を設定して6桁コードを承認するか、APIキーを作成する。5) CLI例として `muse4ai login` の後に `muse4ai assign scriptwriter "Write three opening lines for the launch video" --request-id launch-01 --wait` を実行する。手順はREADMEに記載されているが、実用性・再現性は未確認。

## 変更履歴

- 2026-12-16: 初回登録
