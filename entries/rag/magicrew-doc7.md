---
name: "doc7"
genre: "rag"
url: "https://github.com/magicrew/doc7"
repo: "magicrew/doc7"
license: "MIT"
stars: 623
language: "Go"
created: "2026-08-02"
updated: "2026-08-07"
forks: 39
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 508
archived: false
flags: ["unverified"]
risk_notes: "README掲載の変換品質・ベンチマーク結果はプロジェクト側の報告で、独立検証ではない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/bkdgiffug/status/2124639563251400797"]
fetched_at: "2026-12-27T05:52:11.915563+00:00"
---

# doc7

## 出来ること

- PDF、Officeファイル、スキャン、スクリーンショット、図表、数式、図などを、OpenAI互換のマルチモーダルモデルを通じて検索・引用・推論に使えるMarkdownへ変換するCLI。READMEはLM StudioやOllamaのローカルモデル、およびリモートエンドポイントに対応すると説明している。

## 目的・背景

- 文書のページ全体を画像として扱い、文字抽出だけにとどまらず、ページ内の表・数式・図表・図の関係などもMarkdown化することを目的としている。品質やベンチマークの数値はREADMEに掲載されたプロジェクト側の説明・報告であり、独立検証ではない。

## 依存関係

- READMEでは、利用者が用意するOpenAI互換のマルチモーダルモデルを使用し、LM StudioまたはOllamaのローカルモデルを例示している。READMEは必須のOCRスタックはないと説明している。

## 実行条件

- READMEにはmacOS、Linux、Windows向けのCLIアーカイブとインストール手順がある。ローカル利用ではLM StudioまたはOllamaを起動し、画像を理解できるビジョンモデルを用意する。リモートエンドポイントも設定可能で、初回のリモート変換時には文書内容が端末外へ送信される旨を警告するとREADMEにある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. README記載のOS別インストーラーを実行する。
2. LM StudioまたはOllamaでローカルのビジョンモデルを起動する。
3. `doc7 report.pdf` のように入力ファイルを指定して変換する。初回起動時はローカルモデルのエンドポイントを検出し、選んだモデルを端末に保存する。リモートエンドポイントを使う場合は `doc7 setup` で設定する。

## 変更履歴

- 2026-12-27: 初回登録
