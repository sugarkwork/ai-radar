---
name: "Nano Banana - Gemini CLI Extension"
genre: "image-gen"
url: "https://github.com/gemini-cli-extensions/nanobanana"
repo: "gemini-cli-extensions/nanobanana"
license: "Apache-2.0"
stars: 1156
language: "TypeScript"
created: "2025-09-19"
updated: "2026-06-25"
forks: 140
open_issues: 52
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 124
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿文は「Gemini 4」「Nano Banana 3」と紹介していますが、対象リポジトリのREADMEはNano Banana 2を既定とし、gemini-3.1-flash-image-preview、gemini-3-pro-image-preview、gemini-2.5-flash-imageを対応モデルとして記載しています。 投稿文は「Gemini 4」「Nano Banana 3」と紹介していますが、READMEではNano Banana 2（gemini-3.1-flash-image-preview）がv1.0.11以降の既定モデルとされ、対応モデルはgemini-3.1-flash-image-preview、gemini-3-pro-image-preview、gemini-2.5-flash-imageです。投稿のモデル名とREADMEの対応状況は一致しません。API利用料金や利用枠は添付READMEでは確認できません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/mr_mofun/status/2132000187380109607"]
fetched_at: "2026-12-27T05:08:01.186658+00:00"
---

# Nano Banana - Gemini CLI Extension

## 出来ること

- Gemini CLIから画像生成、既存画像の編集、写真の復元を行う拡張です。READMEには、アイコン、シームレスパターン、画像ストーリー、図表の生成コマンドも掲載されています。

## 目的・背景

- Gemini CLI上でNano Bananaモデルを使った画像生成・操作を行うための拡張として説明されています。

## 依存関係

- README記載の前提条件は、Gemini CLI、Node.js 20以上、npm、Gemini APIキーです。APIキーはNANOBANANA_API_KEY環境変数に設定します。

## 実行条件

- READMEではNano Banana 2（gemini-3.1-flash-image-preview）を既定モデルとし、Nano Banana Pro（gemini-3-pro-image-preview）とNano Banana v1（gemini-2.5-flash-image）も対応モデルとして挙げています。NANOBANANA_MODEL環境変数でモデルを指定できます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Gemini CLIを導入・設定し、Node.js 20以上とnpmを用意する。
2. Gemini APIキーを取得し、NANOBANANA_API_KEY環境変数に設定する。
3. `gemini extensions install https://github.com/gemini-cli-extensions/nanobanana` を実行する。
4. Gemini CLIを再起動し、例として `/generate "a watercolor painting of a fox in a snowy forest"` を実行する。

## 変更履歴

- 2026-12-27: 初回登録
