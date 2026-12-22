---
name: "WaveFunctionCollapse"
genre: "other"
url: "https://github.com/mxgmn/WaveFunctionCollapse"
repo: "mxgmn/WaveFunctionCollapse"
license: "unknown"
stars: 25654
language: "C#"
created: "2016-09-30"
updated: "2026-10-15"
forks: 1379
open_issues: 11
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 31088
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Yarad_ai/status/2134303837624189034"]
fetched_at: "2026-12-21T19:26:22.551577+00:00"
---

# WaveFunctionCollapse

## 出来ること

- 入力ビットマップに含まれる NxN ピクセルパターンを使い、局所的に似た出力ビットマップを生成します。READMEでは、出力に入力由来のパターンだけを含める条件と、十分な数の出力におけるパターン分布を入力に近づける条件を説明しています。生成中に制約の矛盾が起きると、出力を返さず終了する場合があります。

## 目的・背景

- 入力画像の局所的なパターンを保ちながら、新しいビットマップを生成するアルゴリズムです。READMEによると、入力パターンを数え、出力領域の候補状態を観測と伝播で絞り込みます。

## 依存関係

- 添付されたREADMEには依存関係の記載がありません。

## 実行条件

- 添付されたREADMEには、このリポジトリの実行に必要なOS、実行環境、依存関係の詳細な記載がありません。READMEは公式リリースにWindows版があると案内していますが、具体的な実行条件は確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のアルゴリズム概要：1. 入力ビットマップを読み込み、NxNパターンを数える。必要に応じて回転・反転パターンを追加する。2. 出力サイズのwave配列を作成し、全候補パターンを許可した初期状態にする。3. 非ゼロのエントロピーが最小の要素を選び、入力パターンの分布に従って状態を確定する。4. その観測で得た情報を伝播させ、観測と伝播を繰り返す。5. 全要素が確定状態なら出力を返し、矛盾状態なら出力を返さず終了する。これはREADMEのアルゴリズム説明であり、実行・再現確認はしていません。

## 変更履歴

- 2026-12-22: 初回登録
