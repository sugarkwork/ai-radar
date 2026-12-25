---
name: "Localsmith"
genre: "coding-agent"
url: "https://github.com/PranavSingla101/localsmith"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は攻撃テスト259件とするがREADMEは276件と記載。 確認結果（公式READMEとの相違）: 投稿のQwen 4 35B評価は10/8/10。READMEの現在の設定では9/9/8で、モデル量子化・実行条件も明記されている。 確認結果（公式READMEとの相違）: 投稿の通信に関する断定には例外がある。READMEはブラウザーとパッケージ関連の承認後の通信を明記。 投稿とREADMEで攻撃テスト数とモデル評価結果が異なるため、READMEの数値を採用。コードや会話が常にMac内に留まるという無条件の保証はできない。ブラウザーとパッケージ関連には承認後の通信がある。作者によると第三者のセキュリティレビューは未実施。動作と防御性能は独立検証していない。"
repo: "PranavSingla101/localsmith"
stars: 0
forks: 0
open_issues: 0
size_kb: 2611
language: "Rust"
created: "2026-11-25"
updated: "2026-12-25"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/KOF97AI/status/2136330318949085313"]
fetched_at: "2026-12-25T08:30:55.213182+00:00"
---

# Localsmith

## 出来ること

- READMEによると、ファイルの検索・編集、コマンド実行、プロジェクトのテストが可能。Manual、Plan、Accept editsの3モードがあり、変更前の承認方法が異なる。ファイルの変更は1日以内ならメッセージ単位で戻せるが、コマンドの副作用は戻せない。

## 目的・背景

- 作者はMac上のローカルモデルでコード編集を行い、モデルの自己申告とアプリが記録した結果を区別する設計を説明している。Swiftアプリと独立したRustコアがプライベートなパイプで通信する。READMEでは276件の攻撃テストと、安全規則を一つずつ外して検出を確認する検査を説明している。

## 依存関係

- ツールを使用できるローカルモデルと、Ollamaまたはllama.cppが必要。llama.cppではGGUFモデルをHugging Faceのキャッシュに置き、llama-serverを指定する。ビルドにはXcode 26以降、Rust 1.99.1、Apple Development証明書が必要。

## 実行条件

- Apple Silicon搭載MacとmacOS 26以降が必要。作者が試した環境はM5・32 GBの1台。配布済みアプリはなく、自分でビルドする。コマンドはネットワークなしのサンドボックスで実行され、ローカルサーバーを開くテストやSwift・Xcodeのビルドが失敗する場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 必要な環境とApple Development証明書を用意し、READMEの手順に従って `git clone https://github.com/PranavSingla101/localsmith.git`、`cd localsmith`、`make build`、`open build/Localsmith.app` を順に実行する。Ollamaを起動するか、設定のModelsでllama-serverを選択する。Newからプロジェクトフォルダーとモデルを選ぶ。モデルの取得機能はない。

## 変更履歴

- 2026-12-25: 初回登録
