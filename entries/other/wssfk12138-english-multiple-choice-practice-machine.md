---
name: "英语刷题机"
genre: "other"
url: "https://github.com/wssfk12138/english-multiple-choice-practice-machine"
repo: "wssfk12138/english-multiple-choice-practice-machine"
license: "GPL-3.0"
stars: 130
language: "Python"
created: "2026-08-04"
updated: "2026-12-03"
forks: 18
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 35
size_kb: 8344
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿文は対象ソフトがWindowsとAndroidの両方にあると主張するが、このリポジトリのREADMEはWindowsアプリとして説明し、Android版は別リポジトリに案内している。 投稿文はWindowsとAndroidの両対応を述べていますが、このリポジトリのREADMEが案内する対象はWindows 10/11で、Android版は別リポジトリへのリンクです。このリポジトリ自体のAndroid対応は確認できません。記載された機能・効果はREADMEの説明に基づき、独立した実機検証ではありません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/bkdgiffug/status/2120761005927973103"]
fetched_at: "2026-12-05T18:23:43.670905+00:00"
---

# 英语刷题机

## 出来ること

- READMEによると、英語の客観式問題を練習し、年別の問題やランダムな篇目を解いて採点できます。誤答の記録・再演習、単語帳、モデルを使った誤答分析や単語翻訳、Word/PDFの問題草稿取り込み、ESQ形式での問題共有を備えています。モデルを使わない基本的な練習と採点も可能と説明されています。

## 目的・背景

- 問題集を継続して取り込み、整理・共有しながら英語の客観式問題を練習するためのWindowsローカルアプリとして紹介されています。READMEはデータをローカル保存する設計を掲げています。

## 依存関係

- README記載の検証環境はPython 3.12.13、Node.js 24.x、pnpm 11.xです。モデル支援を使う場合は利用者が設定するAPI接続または互換ローカルサービスが必要です。旧形式の.doc変換にはMicrosoft Word COMが必要とされています。

## 実行条件

- READMEが案内する対象環境はWindows 10/11です。公開互換性確認済みの環境はWindows 10/11、Python 3.12.13、Node.js 24.x、pnpm 11.xです。Windows向けにインストーラーとZIPが案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの「快速开始」によると、初回起動時に内蔵の考研英語一・二のESQ題庫が自動で検証・導入されます。追加のWord/PDF問題を取り込む場合は、アプリの「導入題庫」画面で対象題庫とファイルを選び、必要に応じて答案・音声を指定して草稿を確認し、校正後に題庫へ登録します。モデル支援は任意です。

## 変更履歴

- 2026-12-05: 初回登録
