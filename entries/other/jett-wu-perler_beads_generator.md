---
name: "Perler Beads Generator"
genre: "other"
url: "https://github.com/Jett-Wu/Perler_Beads_Generator"
repo: "Jett-Wu/Perler_Beads_Generator"
license: "MIT"
stars: 69
language: "TypeScript"
created: "2026-05-18"
updated: "2026-10-11"
forks: 27
open_issues: 2
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 14
size_kb: 15449
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/dextune/status/2121807908484600005"]
fetched_at: "2026-12-17T07:36:21.585810+00:00"
---

# Perler Beads Generator

## 出来ること

- 画像を拼豆格ごとにサンプリングして図案に変換し、カートゥーン／写実スタイル、色数上限、許容差、背景処理を設定できる。MARD色パレット、描画・文字ツール、複数レイヤー、参照画像を使った手動トレース、色ごとの使用数と袋数の見積もり、3Dプレビューを備える。PNG／PDF図案、Excel使用量一覧、編集可能なJSON記録を出力できる。画像の変換と編集はブラウザー内で行い、画像をサーバーにアップロードしないとREADMEは説明している。

## 目的・背景

- 画像を印刷可能な拼豆図案に変換し、手作業で編集して制作に使うためのブラウザー向けエディター。READMEは、MARD色は色合わせと表示に使われ、実物の色はロット・照明・画面表示で異なる場合があること、JSON記録は編集プロジェクトの復元用で一般的な画像交換形式ではないことを説明している。

## 依存関係

- README記載の技術スタックはReact、TypeScript、Three.js、Canvas API。

## 実行条件

- READMEではデスクトップ利用を主な対象とし、画面比率・解像度・ブラウザー拡大率に応じたレイアウト対応を記載。ローカル開発にはNode.js/npm環境が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの「本地运行」に従い、リポジトリで `npm install` を実行し、続けて `npm run dev` を実行する。ビルドする場合は `npm run build`。GitHub Pagesへデプロイする場合は、`main` にpushし、リポジトリの Settings → Pages で Build and deployment を GitHub Actions に設定する。

## 変更履歴

- 2026-12-17: 初回登録
