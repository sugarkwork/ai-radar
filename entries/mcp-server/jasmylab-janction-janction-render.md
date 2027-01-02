---
name: "JANCTION Render"
genre: "mcp-server"
url: "https://github.com/JasmyLab-JANCTION/janction-render"
repo: "JasmyLab-JANCTION/janction-render"
license: "MIT"
stars: 6
language: "Python"
created: "2026-09-30"
updated: "2026-12-25"
forks: 1
open_issues: 1
commits_30d: 59
commit_cadence: "daily"
commits_90d: 100
size_kb: 21113
archived: false
flags: ["unverified"]
risk_notes: "料金、無料クレジット、利用上限は変動するとREADMEに記載されている。現行の具体的な金額・上限はこの確認では不明。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2130293826887492028"]
fetched_at: "2027-01-01T23:39:20.627862+00:00"
---

# JANCTION Render

## 出来ること

- Blenderの`.blend`ファイル、`bpy`スクリプト、glTF・FBX・USD形式の3Dファイルを送信し、クラウドGPUでプレビューや最終レンダリングを行うMCPサーバー／HTTP API。フレーム画像やMP4を受け取れる。READMEによると、プレビューは暗すぎる、白飛び、ライトがない、オブジェクトがフレーム外などの問題を示し、修正用の`bpy`コードを返す。

## 目的・背景

- READMEは、ローカルにBlenderやGPUを用意せず、AIエージェントからクラウドGPUで3Dシーンを作成・レンダリングする用途を掲げている。既存シーンの送信にも対応すると説明している。

## 依存関係

- READMEのクイックスタートではCodexやClaude CodeなどのMCPクライアントから接続する手順を掲載。端末からは`uvx janction-render try`でサンプルをレンダリングする例がある。READMEのバッジにはPython 3.11+とある。

## 実行条件

- READMEはローカルBlenderおよびローカルGPU不要と説明している。Codex・Claude CodeではMCP URLを登録し、必要に応じてログインする手順が記載されている。初回クレジットにカード不要との記載もあるが、現在の料金・クレジット・利用上限はREADMEが案内する料金ページ等で確認が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Codexでは`codex mcp add janction-render --url "https://render.janction.jp/mcp?src=github"`を実行し、表示されたログイン手順に従う。続けて、レンダリング対象のシーンまたはスクリプトを指定してプレビューを依頼し、返された判定と修正案を確認する。READMEにはClaude Code用のMCP登録例と、AIアプリを使わない`uvx janction-render try`の例もある。

## 変更履歴

- 2027-01-02: 初回登録
