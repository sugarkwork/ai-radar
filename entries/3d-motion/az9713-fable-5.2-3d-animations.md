---
name: "3D Style Atlas"
genre: "3d-motion"
url: "https://github.com/az9713/fable-5.2-3d-animations"
flags: ["unverified"]
risk_notes: "ライセンスは不明。コードや生成素材の利用・再配布条件は確認できない。README記載のテスト結果は作者の報告。 GitHub APIでライセンスを確認できていません。"
repo: "az9713/fable-5.2-3d-animations"
stars: 23
forks: 3
open_issues: 0
size_kb: 9290
language: "JavaScript"
created: "2026-11-13"
updated: "2026-11-14"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 40
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/CY160909/status/2123606505484079197"]
fetched_at: "2026-12-25T08:12:59.413773+00:00"
---

# 3D Style Atlas

## 出来ること

- 13系列の100種類のThree.jsアニメーションと100種類の芸術表現を閲覧できる。アニメーションの短いサンプルは音付き。テーマを入力してCopy promptを押すと、スタイルのソース、描画用・音響用のコードを含むプロンプトをコピーできる。プレイヤーにはSRTによるタイミング調整、WebM録画、WAV保存の機能が記載されている。

## 目的・背景

- 3Dアニメーションの表現を比較し、自分のテーマで再制作する際にClaudeへ参考コードを渡すためのライブラリ。READMEによればアニメーションはコードで構築され、3Dモデル・画像・テクスチャファイルを使用しない。芸術表現はシーンに適用するポストシェーダーとして整理されている。

## 依存関係

- ページはjsDelivrからThree.js、Google Fontsからフォントを読み込む。自動チェックはNode.jsで実行する。

## 実行条件

- ローカル閲覧にはHTTPサーバーを使う。ページがfetchでスクリプトを読み込むため、file://で直接開く方法はREADMEで非対応とされている。外部リソースの読み込みにはインターネット接続が必要。OSや必要バージョンの指定は添付READMEにない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのルートから `cd atlas`、続いて `python -m http.server 8000` を実行する。ブラウザーで `http://localhost:8000` を開く。カードでスタイルを確認し、テーマを入力してCopy promptを押す。READMEではコピーした内容をClaudeに貼り付ける手順を案内している。

## 変更履歴

- 2026-12-25: 初回登録
