---
name: "英语之道 · CETPath"
genre: "other"
url: "https://github.com/luohui1/CETPath"
repo: "luohui1/CETPath"
license: "MIT"
stars: 284
language: "TypeScript"
created: "2026-11-18"
updated: "2026-12-25"
forks: 27
open_issues: 3
commits_30d: 63
commit_cadence: "daily"
commits_90d: 100
size_kb: 11567
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は137セットの試験問題、解答・解説、訳文、音声を収録すると述べるが、READMEは著作権保護対象の試験問題、問題集、公式音声、第三者解説資料を提供・内蔵・ホストしないと明記している。 READMEは試験問題・音声資料を内蔵、配布、ホストしないと明記。投稿の「137套完整试卷」および答案・訳文・音声の収録は確認できず、READMEの説明と矛盾するため、このリポジトリがそれらを配布するとは扱わない。日本語UI対応はREADMEから確認できない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/fhwofjow51260/status/2125566809457979483"]
fetched_at: "2026-12-28T21:13:18.787663+00:00"
---

# 英语之道 · CETPath

## 出来ること

- READMEによると、個人で用意したPDFや練習資料をブラウザー上で読み、手書き注釈、単語検索、文の翻訳、計時練習に使う学習ワークスペース。OpenAI互換APIを設定すると、文書の文脈に基づくAI助教機能を利用できると説明されている。語彙学習にはFSRSによる間隔反復、語根・関連語の表示、音声練習なども記載。これらはREADME上の機能説明であり、独立した動作検証はしていない。

## 目的・背景

- 読解、精聴、口語練習、語彙学習、AIへの質問を、ローカル資料と学習記録を中心に扱うツールとして説明されている。READMEはソフトウェアと学習資料を分離し、著作権のある試験問題や音声資料を同梱・配布しないとしている。

## 依存関係

- README記載の主な構成はReact 19、TypeScript 5.8、Vite 6、Tailwind CSS 4、PDF.js、Dexie/IndexedDB、Workbox。AI助教には利用者自身のOpenAI互換APIキーを設定する。ローカル開発ではNode.js 20以上とPython 3が必要と記載。

## 実行条件

- READMEの手順は、リポジトリをcloneし、`npm install`、`npm run dev`を実行するもの。Node.js 20以上とPython 3が必要とされる。AI機能には利用者自身のOpenAI互換APIキーが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のコマンド: `git clone https://github.com/luohui1/CETPath.git` → `cd CETPath` → `npm install` → `npm run dev`。起動後、個人で合法的に保有する学習PDFを読み込む。AI助教を使う場合は設定画面でOpenAI互換APIキーを入力する。

## 変更履歴

- 2026-12-28: 初回登録
