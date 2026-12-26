---
name: "AI Character Sheet Maker"
genre: "other"
url: "https://github.com/FURUYAN1234/character-sheet-maker"
repo: "FURUYAN1234/character-sheet-maker"
license: "MIT"
stars: 2
language: "JavaScript"
created: "2026-04-02"
updated: "2026-12-25"
forks: 0
open_issues: 0
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 47
size_kb: 5140
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: README冒頭は現行仕様をv1.6.7と記す一方、機能一覧表はアプリ版を1.5.6と記載しており、版情報が一致しない。 README内で現行版をv1.6.7とする記載と、機能一覧表のアプリ版を1.5.6とする記載が食い違う。対象版をREADMEだけでは確定できない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/FURUYAN123456/status/2132882219018727574"]
fetched_at: "2026-12-26T09:28:46.599263+00:00"
---

# AI Character Sheet Maker

## 出来ること

- 体型、顔立ち、衣装、役割、声質イメージなどの設計項目を編集し、プロバイダー向けプロンプトを組み立ててキャラクター参照シートを生成する。プリセット、ランダム化、項目ロック、テキスト詳細生成、Gemini/OpenAIによる画像生成に対応するとREADMEに記載。生成PNGは1120×1584で、設計JSONを埋め込んで後からプロンプトを復元できると説明されている。

## 目的・背景

- 漫画・物語・AI画像生成のため、キャラクター設計を編集可能なパラメータとして整理し、後続の制作工程へ渡せる参照シートを作るツールとして説明されている。

## 依存関係

- READMEのバッジにはReact 19 / Vite 6と記載。AI API機能にはインターネット接続と選択した事業者のAPIキーが必要で、API料金は別途。Windows用ローカルZIPの初回起動時にNode.js、アプリ依存関係、MCP接続用ビルドを準備すると説明されている。

## 実行条件

- ブラウザー版デモのほか、Windows用ローカルアプリZIPが案内されている。ローカル版はZIP全体を展開し、Windowsでstart_character_sheet_app.batをダブルクリックして起動する手順。AI API機能の利用にはインターネット接続と対応するAPIキーが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Windows版はZIPをすべて展開し、start_character_sheet_app.batを実行する。アプリでGeminiまたはOpenAIとAPIキーを選び、キャラクターの設計項目を編集して必要な項目をロックし、プリセットまたはランダム化を使う。必要に応じてテキスト詳細を生成し、シートを生成する。

## 変更履歴

- 2026-12-26: 初回登録
