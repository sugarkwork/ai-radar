---
name: "carl-3d-ppt"
genre: "coding-agent"
url: "https://github.com/LearnPrompt/carl-3d-ppt"
repo: "LearnPrompt/carl-3d-ppt"
license: "MIT"
language: "JavaScript"
created: "2026-12-10"
updated: "2026-12-13"
forks: 12
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 141132
archived: false
flags: ["unverified"]
risk_notes: "READMEにあるオフライン動作、60 fps、画質や自動検証の効果は作者の説明で、独立した実機検証は未実施。再現性と実用性も未確認。"
stars: 110
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2133155193801871557"]
fetched_at: "2026-12-26T02:38:53.561275+00:00"
---

# carl-3d-ppt

## 出来ること

- PPTや原稿から、3Dシーンを操作できる単一HTMLプレゼンを作るためのスキルと制作スクリプトを提供する。READMEはThree.js、GLBモデル、フォント、任意の音声をHTMLへ内包する構成、ページごとのシーン・照明、ドラッグ操作や自動再生を説明している。Blenderでモデルを作りCyclesで焼き込み、Meshoptで圧縮してGLBを書き出す手順も掲載されている。これらの動作・性能の記述は作者による説明で、独立検証は未確認。

## 目的・背景

- 資料やプレゼンを、ページごとの3Dシーンと音声を含むオフライン再生可能なインタラクティブHTMLにまとめる制作手順を提供する。READMEでは、文字の可読性を保つスタイル制約と、ページごとに異なる画風を使う制作方針を掲げている。

## 依存関係

- README記載: Node.jsコマンドでビルド・撮影・録画・自己テストを実行する。高精細な例の再生成にはBlender 5.2以上が必要。録画と撮影はローカルChromeのGPUを使うと説明されている。個別のNode.js／Chrome対応バージョンはREADMEに記載なし。

## 実行条件

- READMEの例では、`npx skills add LearnPrompt/carl-3d-ppt`でスキルを導入し、`node scripts/build.mjs`、`shoot.mjs`、`record.mjs`、`selftest.mjs`を実行する。Blender工程の例はBlender 5.2以上を要求し、記載された実行パスはmacOS向け。導入先エージェントやOSごとの条件の詳細は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Claude Code、Codex、Cursor、Antigravity向けとしてREADMEに示された`npx skills add LearnPrompt/carl-3d-ppt`を実行する。2. AIアシスタントへ作成したいテーマ、実データ、ページ数などを指示する。3. ローカル制作では`assets/template.html`を複製し、`node scripts/build.mjs deck.src.html`でHTMLを生成する。4. 必要に応じて`shoot.mjs`、`record.mjs`、`selftest.mjs`を実行する。Blenderを使う例では、README掲載のBlender 5.2以上向けスクリプトを実行してモデルと焼き込みを生成する。

## 変更履歴

- 2026-12-26: 初回登録
