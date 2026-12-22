---
name: "TypewriterJS"
genre: "link-asset"
url: "https://github.com/tameemsafi/typewriterjs"
repo: "tameemsafi/typewriterjs"
license: "MIT"
language: "JavaScript"
created: "2017-02-15"
updated: "2026-12-08"
forks: 232
open_issues: 2
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 6
size_kb: 1667
archived: false
flags: ["unverified"]
risk_notes: "READMEには対応する自然言語の一覧がありません。ArabicやThaiなどのスクリプトでのテキスト整形への言及はありますが、日本語対応の明示的な根拠は確認できません。"
stars: 2665
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135466152302350690"]
fetched_at: "2026-12-22T22:46:42.654977+00:00"
---

# TypewriterJS

## 出来ること

- 文字列を1文字ずつ表示・削除するタイプライター風アニメーションをWebページに追加できます。文字列のループ、カーソル表示、入力・削除速度の設定、文字列のHTML表示、絵文字などを分割するカスタム関数に対応します。READMEでは、SafariでArabicやThaiなどのスクリプトの文字整形を改善する設定も説明されています。

## 目的・背景

- READMEは、基本版を「typewriter effect」の実装として案内し、Reactコンポーネントのoptions変更に関するv3の変更点にも触れています。

## 依存関係

- 利用方法としてnpmまたはyarnでのインストール、あるいはunpkg/jsDelivrからのCDN読み込みが示されています。READMEには、利用者側のアプリに必要な依存関係一覧は記載されていません。

## 実行条件

- README記載のブラウザー対応範囲はBaseline Widely available（直近30か月にリリースされたブラウザーを含む）です。v3ではInternet Explorer 11など古いブラウザーのサポートを終了しています。Node.js 24以上という条件は、このリポジトリのビルドとテストに関するもので、ライブラリを導入するWebサイトやアプリの条件ではないとREADMEに明記されています。

対応言語: READMEに対応自然言語の一覧はありません。文字列の分割と表示を提供すると説明し、SafariでArabicやThaiなどのスクリプトの文字整形を改善する設定を記載しています。（出典: https://github.com/tameemsafi/typewriterjs）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npmの場合は `npm i typewriter-effect`、yarnの場合は `yarn add typewriter-effect` を実行します。Core版はバンドル済みJavaScriptが必要です。READMEの例では `import Typewriter from 'typewriter-effect/dist/core';` と読み込み、`new Typewriter('#typewriter', { strings: ['Hello', 'World'], autoStart: true });` で開始します。CDNを使う場合はREADME記載のunpkgまたはjsDelivrのscript URLを読み込みます。

## 変更履歴

- 2026-12-22: 初回登録
