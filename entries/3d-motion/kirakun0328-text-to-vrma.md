---
name: "Text-To-VRMA"
genre: "3d-motion"
url: "https://github.com/Kirakun0328/text-to-vrma"
repo: "Kirakun0328/text-to-vrma"
license: "MIT"
stars: 239
language: "JavaScript"
created: "2026-07-14"
updated: "2026-11-17"
forks: 28
open_issues: 6
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 24
size_kb: 25983
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能説明は作者による記載。独立した実機検証は確認していない。ARDYエンジンは任意の追加セットアップが必要で、README記載では約20GBのダウンロードが必要。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/AKhomssi/status/2138065781544059352"]
fetched_at: "2026-12-31T12:39:27.412895+00:00"
---

# Text-To-VRMA

## 出来ること

- テキストの指示からVRMキャラクター向けのモーションを生成し、VRMA（.vrma）ファイルとして保存できるWebアプリ。READMEにはLLMキーフレームとNVIDIA ARDYの2種類の生成エンジン、VRM 0.x／1.0の読み込み、再生、GIF・動画書き出しが記載されている。生成モーションの品質補助については、幾何学的な計測に基づくもので品質を保証しないとREADMEに明記されている。

## 目的・背景

- テキストで指定した動きをVRMキャラクター上で生成・再生し、VRMA対応アプリで利用できるファイルとして書き出す用途。

## 依存関係

- ソースから使う場合はNode.js 20以上とgitが必要。LLMキーフレーム生成にはOpenAI APIキー、Claude APIキー、Codexプランのいずれかが必要。ARDYローカルエンジンを使う場合は追加セットアップがあり、READMEではPython 3.10以上、git、約20GBのダウンロードを挙げている。

## 実行条件

- ブラウザ版はREADME記載の手順で依存関係をインストールし、開発サーバーを起動する。Electron版はビルド後に起動する。Windows向けにはビルド済みPortable版の案内がある。READMEではmacOS向けの.app／.dmgは生成しないとしている。

対応言語: READMEはモーション生成の入力文について日本語対応を明記。UIは日本語、英語、中国語、韓国語に対応すると記載。ほかの入力言語の対応範囲はREADMEから確認できない。（出典: https://github.com/Kirakun0328/text-to-vrma）
日本語対応: モーション生成の入力文は日本語対応とREADMEに明記。UIも日本語に対応。（出典: https://github.com/Kirakun0328/text-to-vrma）

## 最短手順

- ソースからブラウザ版を起動する場合：`git clone https://github.com/Kirakun0328/text-to-vrma.git`、`cd text-to-vrma`、`npm install`、`npm run dev`。起動後、生成エンジンを選び、テキストで動きを指定してモーション生成・再生を実行する。

## 変更履歴

- 2026-12-31: 初回登録
