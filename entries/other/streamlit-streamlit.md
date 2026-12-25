---
name: "Streamlit"
genre: "other"
url: "https://github.com/streamlit/streamlit"
repo: "streamlit/streamlit"
stars: 46959
forks: 4505
open_issues: 1205
size_kb: 1333091
language: "Python"
created: "2019-08-24"
updated: "2026-12-24"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2135925427957088533"]
fetched_at: "2026-12-25T02:39:43.680278+00:00"
---

# Streamlit

## 出来ること

- Pythonでダッシュボード、予測アプリ、承認ワークフローを構築できる。READMEでは st.data_editor による表編集、st.line_chart による可視化、st.chat_input と st.write_stream によるチャット画面を紹介している。作者はMCPクライアントからアプリをツールとして利用できると説明している。

## 目的・背景

- データ処理と画面をPythonで記述し、フロントエンドとAPI層を別途実装する負担を減らすことを目的とする。READMEには需要予測を編集し、SQLiteへ保存する例がある。

## 依存関係

- Streamlitをpipでインストールする。READMEの需要予測例ではNumPy、pandas、Python標準ライブラリのsqlite3も使用する。

## 実行条件

- Python環境でStreamlitをインストールし、アプリのPythonファイルを用意する。需要予測例ではplans.dbに書き込むため、実行ディレクトリへの書き込み権限が必要になる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install streamlit` を実行する。`streamlit_app.py` に `import streamlit as st` と `st.title("My dashboard")` を保存し、`streamlit run streamlit_app.py` で起動する。

## 変更履歴

- 2026-12-25: 初回登録
