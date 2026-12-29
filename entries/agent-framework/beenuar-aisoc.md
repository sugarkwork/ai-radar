---
name: "AiSOC"
genre: "agent-framework"
url: "https://github.com/beenuar/AiSOC"
repo: "beenuar/AiSOC"
license: "AGPL-3.0"
stars: 9797
language: "Python"
created: "2026-05-02"
updated: "2026-12-29"
forks: 1132
open_issues: 40
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 266894
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能・動作例や性能に関する説明はプロジェクト作者の記述。独立した実機検証は行っていない。READMEによるとルールライブラリ7,409件中、実行可能なのは3,525件。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/shenxiankk/status/2130350191555600696"]
fetched_at: "2026-12-29T02:12:50.175191+00:00"
---

# AiSOC

## 出来ること

- READMEによると、セキュリティテレメトリを正規化し、実行可能な検知ルールで検知してインシデントにまとめ、AIエージェントで調査し、対応案を提示する。エージェントのプロンプトとツール呼び出しを記録し、対応をベンダーへ送る前に人が承認する構成。脅威インテリジェンスの追加情報で過去の収集データを再スキャンする説明もある。これらは作者の説明で、独立した動作確認ではない。

## 目的・背景

- セキュリティ運用のテレメトリ取り込みから脅威検知・調査・対応提案までを、自ホスト環境で扱うAI Security Operations Centerとして公開されている。

## 依存関係

- READMEのQuick startではDocker Compose v2、Python 3.9以上、bashを挙げている。Docker VMにメモリ8 GBと空きディスク20 GBが必要と記載。初回起動時に約2 GBのモデルをダウンロードする。

## 実行条件

- README記載の基本手順は `git clone https://github.com/beenuar/AiSOC && cd AiSOC` の後に `make up`。Windowsまたは前提ツール未導入の環境向けにPowerShellのインストーラーも案内されている。READMEは初回起動時に`.env`と各種シークレットを生成し、管理者パスワードを表示すると説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startに従い、リポジトリをcloneしてディレクトリへ移動し、`make up`を実行する。起動後、表示されたアドレスでサインインする。READMEは `make smoke` でイベントを投入し、取り込みから検知・相関・Postgres・API読み出しまでを確認する手順も掲載している。

## 変更履歴

- 2026-12-29: 初回登録
