---
name: "ReadAware"
genre: "other"
url: "https://github.com/ahpxex/read-aware"
repo: "ahpxex/read-aware"
license: "AGPL-3.0"
stars: 610
language: "TypeScript"
created: "2026-01-09"
updated: "2027-01-01"
forks: 56
open_issues: 9
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 129234
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/fhwofjow51260/status/2138962942926434431"]
fetched_at: "2027-01-01T22:14:21.865378+00:00"
---

# ReadAware

## 出来ること

- EPUB、MOBI、AZW3、FB2、PDF、DOCX、ODT、RTF、Markdown、TXT、HTML、各種コミック形式などを読める電子書籍リーダー。Calibreの`metadata.db`からライブラリを取り込み、Kindle、KOReader、Koboのハイライトやノートも取り込める。ページ上の文章についてAIに質問でき、書籍・抜粋・ノート・会話をもとに記憶を構築するエージェント機能がある。読み上げ音声、テーマ、辞書、フィードなどのサンドボックス化されたプラグインをマーケットプレイスから導入できる。

## 目的・背景

- 読書、注釈、検索、会話、記憶をひとつのリーダーにまとめるプロジェクト。READMEはローカル優先で、AIを使わずに利用できると説明している。

## 依存関係

- リポジトリはBun workspaceのモノレポで、Turborepoを使用。READMEに記載された構成にはReact 19のWeb UI、Tauri 2のデスクトップシェル、SQLiteのローカルストアが含まれる。AI推論は任意で、選択したモデルプロバイダーを通じて行う。

## 実行条件

- READMEではmacOS、Android、Windows、Linuxを利用可能としている。iOSは公開TestFlightベータでサポートされ、App Store配布は未提供。AI推論を使う場合は選択したモデルプロバイダーを利用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEはリリースのダウンロード先として`https://github.com/ahpxex/read-aware/releases/latest`を案内している。READMEに具体的なインストール手順は記載されていない。

## 変更履歴

- 2027-01-01: 初回登録
