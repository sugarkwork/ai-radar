---
name: "词光 · Word Atlas"
genre: "link-service"
url: "https://github.com/designfuchen/word-atlas"
repo: "designfuchen/word-atlas"
license: "MIT"
stars: 5649
language: "TypeScript"
created: "2026-10-25"
updated: "2026-11-28"
forks: 1207
open_issues: 64
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 30
size_kb: 671419
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、語彙・例文・イラスト・録音は生成され、個別の人手確認は未実施のため誤りが含まれる可能性がある。公式オンライン版はリポジトリ版と独立して更新され、機能が異なる。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/bkdgiffug/status/2120692554538848714"]
fetched_at: "2026-12-04T22:18:53.897872+00:00"
---

# 词光 · Word Atlas

## 出来ること

- イラスト、中英語の語義、例文、英米発音を使った雅思向け語彙学習アプリ。看義選択、画像の文補完、音声識別、綴り練習、FSRSによる復習、学習進捗の星図表示、ローカル進捗の書き出し・復元に対応するとREADMEに記載。語彙データはJSON/CSVで提供される。

## 目的・背景

- イラストと文脈で語義を理解し、音声や能動的な想起、間隔反復で復習する設計。アカウント不要で、学習進捗は端末に保存されるとREADMEに記載。

## 依存関係

- README記載の技術スタックはReact 19、TypeScript、Vite、ts-fsrs、WebGL2。ローカル実行にはNode.js 20以上とnpmが必要。

## 実行条件

- README記載の手順はリポジトリをcloneし、npm ci、npm run devを実行する。初回ダウンロードには時間がかかる場合がある。WebGL2非対応端末では星図に簡易表示を提供すると記載。

対応言語: 学習内容は英語の語彙・例文で、語義に中国語と英語を含む。音声は英音・米音。（出典: https://github.com/designfuchen/word-atlas）
日本語対応: READMEに日本語の学習対応に関する記載は確認できない。不明。（出典: https://github.com/designfuchen/word-atlas）

## 最短手順

- READMEの手順に従い、Node.js 20以上とnpmを用意してリポジトリをcloneし、npm ci、npm run devを実行する。ブラウザーで開発サーバーにアクセスする。

## 変更履歴

- 2026-12-04: 初回登録
