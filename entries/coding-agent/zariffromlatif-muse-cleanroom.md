---
name: "Cleanroom"
genre: "coding-agent"
url: "https://github.com/zariffromlatif/muse-cleanroom"
repo: "zariffromlatif/muse-cleanroom"
license: "MIT"
stars: 1
language: "Python"
created: "2026-10-27"
updated: "2026-10-29"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 22
size_kb: 54365
archived: false
flags: ["unverified"]
risk_notes: "漏えい防止、タスク完了、誤ブロック率、処理時間などの結果はREADMEに記載された作者側のデモ・ベンチマーク報告であり、独立した実測ではありません。READMEの添付本文は末尾が途中で切れているため、後半の記載は確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/beautysheep1/status/2138832622214103122"]
fetched_at: "2027-01-01T12:47:11.435228+00:00"
---

# Cleanroom

## 出来ること

- READMEの説明では、CleanroomはMetaのMuse Code向けフックとして、未信頼入力の読み取り、秘密情報へのアクセス、外向き操作の状態を追跡します。秘密情報を含む操作を検出した場合や、3条件が同一セッションで揃った状態で外向き操作が行われる場合に、拒否または隔離モードでの書き換えを行う設計です。隔離モードではコマンドとアップロード対象ファイルから秘密情報を除去し、サブエージェントの応答も検査してから安全版をMuse Codeへ返すとREADMEは説明しています。

## 目的・背景

- READMEは、エージェントが外部由来の入力を読み、秘密情報にもアクセスでき、外部へ操作できる状態が揃うと、秘密情報が外部へ送信されるおそれがあるという問題を挙げています。CleanroomはMetaの「Rule of Two」を実行時に適用する監視フックとして紹介されています。

## 依存関係

- READMEによると、フック自体は追加依存なしで動作し、READMEのテスト手順ではpytestをインストールします。隔離モードではMuse Spark OpenをBaseten経由で利用すると記載されています。

## 実行条件

- READMEに記載された導入・実行手順は、Muse Codeがインストール済みの環境で `muse plugins install .` と `muse plugins approve cleanroom` を実行し、Museのフックテスターで検査する方法です。モデルキーなしで実行できる確認手順として、フックテスト、pytest、オフラインベンチマーク、プラグイン検証も掲載されています。対応OSや必要なPythonの版は、確認できたREADME本文には記載がありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の手順は、公式リポジトリをcloneし、`pip install -r requirements.txt`、`python -m pytest hooks -q`、`python bench/benchmark.py`、`muse plugins validate .` を順に実行する方法です。Muse Code上で使う場合は `muse plugins install .` と `muse plugins approve cleanroom` の後、`muse plugins hook test cleanroom:pretooluse --fixture fixtures/block-outward-env-read.json` を実行します。

## 変更履歴

- 2027-01-01: 初回登録
