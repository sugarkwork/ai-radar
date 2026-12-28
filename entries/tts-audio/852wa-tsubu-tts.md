---
name: "tsubu-tts"
genre: "tts-audio"
url: "https://github.com/852wa/tsubu-tts"
repo: "852wa/tsubu-tts"
stars: 0
forks: 0
open_issues: 0
size_kb: 51
language: "HTML"
created: "2026-12-28"
updated: "2026-12-28"
archived: false
license: "Apache-2.0"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/8co28/status/2137516109259805027"]
fetched_at: "2026-12-28T21:22:46.265032+00:00"
---

# tsubu-tts

## 出来ること

- READMEによると、505バイトの声データで日本語を読み上げます。ブラウザ内で動作し、入力した文章は外部に送られないと説明されています。速度と高さを変え、WAV形式で保存できます。

## 目的・背景

- 小さなデータでも、ささやき声なら声として聞こえるのではないかという着想から作られたと、投稿者は説明しています。

## 依存関係

- READMEにある作り直し手順では、esbuildをnpmで導入します。

## 実行条件

- READMEではブラウザ内で動作すると説明されています。作り直す場合は `npm i esbuild` の後に `node src/build.mjs` を実行します。対応ブラウザやNode.jsの必要バージョンはREADMEに記載されていません。

対応言語: 日本語の文章読み上げに対応するとREADMEに記載されています。（出典: https://github.com/852wa/tsubu-tts）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公開ページをブラウザで開き、文章を入力して「読む」を押します。読み間違いがある場合は、該当箇所をひらがなにします。辞書を差し替えるには、文章を受け取って読みを返す関数を `yomi` に設定します。読みはカタカナで、`'` は音が下がる所、`/` は区切り、`_` は間を表します。

## 変更履歴

- 2026-12-28: 初回登録
