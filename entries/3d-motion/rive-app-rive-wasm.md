---
name: "Rive Web"
genre: "3d-motion"
url: "https://github.com/rive-app/rive-wasm"
repo: "rive-app/rive-wasm"
license: "MIT"
stars: 1069
language: "TypeScript"
created: "2020-08-17"
updated: "2026-12-16"
forks: 104
open_issues: 63
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 31012
archived: false
flags: ["unverified"]
risk_notes: "元投稿の「モーションデザインスタジオ全体を置き換える」という主張は、このREADMEでは裏付けられていません。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/N01ennn/status/2121695892738629808"]
fetched_at: "2026-12-16T05:42:42.816905+00:00"
---

# Rive Web

## 出来ること

- Riveファイルを扱うJavaScript/TypeScriptおよびWebAssemblyランタイム。高水準APIでインタラクションやアニメーションを操作でき、低水準APIでは複数のアートボード、アニメーション、ステートマシンを1つのキャンバスで扱う独自のレンダーループを構成できます。

## 目的・背景

- WebアプリケーションにRiveを統合するためのランタイムです。

## 依存関係

- READMEではJavaScript/TypeScriptとWebAssemblyを使うランタイムと説明されています。その他の依存関係はREADMEに記載がありません。

## 実行条件

- READMEは主要ブラウザーで利用可能としています。スレッド付きWebGL2ビルドのリプレイワーカーは、クロスオリジン分離されたページなど条件に応じて使用されます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEはWeb向けクイックスタートとAPIドキュメントを案内しています。スレッド付きビルドでページ全体のリプレイワーカーを無効にするには、ランタイムの読み込み前に `RuntimeLoader.setReplayWorker(false)` を呼び出します。個別インスタンスでは `useReplayWorker: false` を指定します。

## 変更履歴

- 2026-12-16: 初回登録
