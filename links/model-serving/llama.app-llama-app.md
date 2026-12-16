---
name: "Llama App"
genre: "model-serving"
url: "https://llama.app/"
pricing: "free"
pricing_detail: "公式サイトはWindows 11アプリをFreeと表示。Macアプリもサイト上で無料ダウンロードとして案内。"
signup_required: false
flags: []
type: "link"
added: "2026-12-16"
first_seen: "2026-12-16"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2121725874231706062"]
fetched_at: "2026-12-17T00:17:37+09:00"
---

# Llama App

## 目的

- llama.cppを使って、MacまたはWindows PC上でオープンモデルを実行し、ローカルでチャットや他アプリからの利用を行うデスクトップアプリ。公式ドキュメントにはLinuxまたはCLI専用向けのインストール方法もある。

## 何ができるか

- 公式ドキュメントによると、Macではアプリをダウンロードし、Windows 11ではMicrosoft Storeからインストールする。アプリは `llama` コマンドラインツールも設定する。LinuxまたはCLI専用の場合、Mac/Linuxでは `curl -LsSf https://llama.app/install.sh | sh`、Windows PowerShellでは `irm https://llama.app/install.ps1 | iex` を実行する手順が記載されている。インストール後は新しいターミナルで `llama --version` を実行して確認する。これは公式資料に記載された手順であり、この候補の独立した実機検証を示すものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 料金

- 公式サイトはWindows 11アプリをFreeと表示し、Mac向けダウンロードも案内している。

## 登録の要否

- 公式のインストール手順にアカウント登録は記載されていない。登録不要であることを独立に確認したわけではない。

## 変更履歴

- 2026-12-16: 初回登録
