---
name: "Slop Sans"
genre: "other"
url: "https://github.com/context-dot-dev/slopsans"
repo: "context-dot-dev/slopsans"
license: "unknown"
stars: 364
language: "Python"
created: "2026-12-22"
updated: "2026-12-23"
forks: 10
open_issues: 4
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 9
size_kb: 86609
archived: false
flags: ["unverified"]
risk_notes: "READMEではChrome on macOSをテスト基準としており、一部アプリではcontextual alternatesが無効になる、句が改行で分割される、下線が単色表示になる場合がある。ルートの開源ライセンスはmeasured情報上unknown。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/KOF97AI/status/2135659219336700156"]
fetched_at: "2026-12-23T20:18:27.499106+00:00"
---

# Slop Sans

## 出来ること

- Slop SansはOpenTypeのcontextual alternatesを使い、英語のAI定型句に下線を表示するフォント。READMEでは「Let that sink in」を入力すると下線が付き、「to the sand」を続けて「into」にすると下線が消える例を示す。エディターはブラウザー内に下書きを保存し、単語数を数え、45語以上の下書きでは先頭160語をチェックする。文章スコアは文章の著者を確定するものではないとREADMEに記載されている。

## 目的・背景

- 文章中の定型句を見つけ、書き手が表現を見直すための補助を提供する。READMEのベンチマークでは、合成英文432文のうち対象フレーズ全体への下線は215件中165件、一部への下線は12件、見逃しは38件、対照文への誤検知は217件中2件。文章スコアの結果はデータセットと閾値の条件に依存し、READMEも下線やスコアだけで著者を判定できないとしている。

## 依存関係

- Next.jsエディターをローカル実行する場合はNode.js 24が必要。READMEにはルート依存関係の全一覧は記載されていない。オフラインエディターのMiniLMモデルは選択した場合にのみ読み込まれる。

## 実行条件

- ローカルのNext.jsエディターはリポジトリルートからplaygroundへ移動してnpm ci、npm run devを実行する。静的サイトはnpm run buildでplayground/out/に生成される。オフラインエディターはdist/index.htmlをChromeで開く。フォントを端末に導入する場合はSlopSans.ttfをダウンロードしてインストールし、contextual alternatesに対応するエディターでフォントを切り替える。WebではSlopSans.woff2をCSSの@font-faceで読み込み、font-feature-settings: "calt" 1を指定する。

対応言語: READMEで機能の対応言語として確認できるのは英語。英語のフレーズと英文ベンチマークが記載されている。（出典: https://github.com/context-dot-dev/slopsans）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 端末ではSlopSans.ttfをダウンロードしてインストールし、contextual alternates対応エディターで文書を開いてSlop Sansに切り替える。WebではSlopSans.woff2をスタイルシートの隣に置き、README掲載の@font-face設定とfont-feature-settings: "calt" 1を指定する。ローカルでエディターを起動する場合はNode.js 24環境でplaygroundに移動し、npm ci、npm run devを実行する。

## 変更履歴

- 2026-12-23: 初回登録
