---
name: "Naidan"
genre: "other"
url: "https://github.com/nwtgck/naidan"
flags: ["low-quality", "unverified"]
risk_notes: "READMEは「Most of this codebase was written by AI, with less human review than usual」と開示している。 一次資料で未確認: 依存関係。"
repo: "nwtgck/naidan"
stars: 50
forks: 2
open_issues: 6
size_kb: 80697
language: "TypeScript"
created: "2026-01-09"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/TheArthiAI/status/2135042642765373489"]
fetched_at: "2026-12-22T06:13:51.756727+00:00"
---

# Naidan

## 出来ること

- READMEによると、ブラウザー内でモデルを実行するほか、OpenAI互換APIやOllamaへ接続して利用できる。テキスト・画像・音声の生成、会話の分岐、Markdown・LaTeX・Mermaidの表示などを掲げている。プライバシー重視・ローカル優先という説明もREADME上の作者の主張であり、独立した実機検証ではない。

## 目的・背景

- READMEは、ネイティブプロセスへの依存を避け、ブラウザーのセキュリティモデル内で動かすことを「radical privacy through minimal trust」の方針として説明している。`file://`で直接開ける方式に加え、HTTPサーバーで静的ファイルを配信する方式やオンライン版も案内している。

## 依存関係

- README記載の利用先は、ブラウザー内でのモデル実行、OpenAI互換API、Ollama。スタンドアロン版はREADME上では追加のランタイム不要とされる。具体的なモデルや外部サービスを使う場合の個別条件は、それぞれの設定・サービスに依存する。

## 実行条件

- READMEでは、スタンドアロン版は配布ZIPを展開して`index.html`をブラウザーで開く手順を案内している。`file://`のOriginをバックエンドが拒否する場合は、静的ホスティング版を展開してHTTPサーバーで配信する方法が示されている。専用サーバーバイナリとオンライン版も選択肢として記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のスタンドアロン手順：1. `naidan-standalone.zip`をダウンロードする。2. ZIPを展開する。3. `index.html`をダブルクリックしてブラウザーで開く。これはREADMEに掲載された手順であり、この審査では実行確認していない。

## 変更履歴

- 2026-12-22: 初回登録
