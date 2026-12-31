---
name: "Efitra"
genre: "rag"
url: "https://github.com/malaloon/efitra"
repo: "malaloon/efitra"
license: "Apache-2.0"
stars: 9
language: "Rust"
created: "2026-12-16"
updated: "2026-12-22"
forks: 0
open_issues: 0
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 10
size_kb: 1680
archived: false
flags: ["unverified"]
risk_notes: "プライバシー保護や検出精度に関する記述はREADMEにある作者側の説明で、独立した実機検証は未確認。READMEには日本語を含む13言語との記載があるが、Efitra全体の入出力機能の対応言語は明記されていない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/ai_hakase_/status/2138553756237148658"]
fetched_at: "2026-12-31T17:55:38.709594+00:00"
---

# Efitra

## 出来ること

- PDF、Word、表計算、HTML、テキスト、OCRで読み取るスキャンや写真について質問できる。小さい文書は全体を利用し、大きい文書は検索して回答にページ番号を付けるとREADMEは説明している。チャットにはローカルモデルを使うClosed、個人情報を置き換えてクラウドモデルへ送るPrivate、同意後に文書を共有するOpenの各モードがある。

## 目的・背景

- READMEでは、個人文書を使ったチャットをローカルで行い、必要に応じて個人情報を伏せてクラウドモデルを利用するアプリとして紹介されている。

## 依存関係

- Tauriアプリ内でRustバックエンドとReact UIを使用。READMEによると、文書処理にPDFiumとONNX Runtime、データ保存にSQLite、ローカルモデル実行にアプリが起動するllama.cppサーバーを利用する。別途Pythonやサービスのインストールは不要と記載されている。

## 実行条件

- Windows 10/11（64-bit）またはApple Silicon搭載Mac（M1以降）。Intel MacとLinuxは未対応。初回セットアップでプライバシーチェッカーと検索モデルをダウンロードし、合計約1.3 GBとREADMEに記載。ローカルモデルを使う場合、GPUは必須ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのWindowsまたはMac向けインストーラーを入手してセットアップする。セットアップ中にプライバシーチェッカーと検索モデルがダウンロードされる。その後、使用するチャットモデルを選択する。READMEにはWindows 10/11とApple Silicon Mac向けの導入手順が記載されている。

## 変更履歴

- 2026-12-31: 初回登録
