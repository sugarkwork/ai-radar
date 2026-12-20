---
name: "pixelbanana skills"
genre: "image-gen"
url: "https://github.com/Moulru/pixelbanana-skills"
repo: "Moulru/pixelbanana-skills"
stars: 0
forks: 0
open_issues: 0
size_kb: 456
language: "unknown"
created: "2026-12-19"
updated: "2026-12-14"
archived: false
license: "MIT"
commits_30d: 6
commits_90d: 6
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
risk_notes: ""
sources: ["https://x.com/dextune/status/2134710434116595963"]
fetched_at: "2026-12-20T22:11:23.136702+00:00"
---

# pixelbanana skills

## 出来ること

- 作者の説明では、チェッカーボードを使ってGeminiの生成画像を1x PNGに変換する。pixelbanana-animは参照画像からスプライトシートとGIFを生成する。pixelbanana-video-animは8方向の待機・歩行アニメーションを扱う。Codex版は実験的なpixelbananaのみ。

## 目的・背景

- 作者は、寸法を文章で指定するだけでは生成画像のセル数が安定しないため、各セルを1画素として読み取る方式を採用したと説明している。アニメーションでは接地線と参照パレットを揃える。

## 依存関係

- Claude Code、Claude in Chrome拡張、画像生成可能なGoogleアカウント、Python 3.11以上、numpy、pillow、scipy。Codex版はChatGPTデスクトップとChrome拡張を使用する。

## 実行条件

- Geminiの画像生成へのログインが必要。ブラウザー操作スクリプトは韓国語UIラベルに対応しており、他のUI言語では画面を見て操作するかラベルを調整する。Codex版ではChrome拡張のファイルURLアクセスを有効にする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeではpixelbananaとpixelbanana-animを ~/.claude/skills/ にコピーし、README記載のrequirements.txtから依存パッケージをインストールする。両スキルの準備後、`/pixelbanana 64 wandering merchant` または `/pixelbanana-anim walk cycle for hero.png` を使用する。Codex版はリポジトリ直下で `python codex/install.py` を実行し、依存パッケージを導入してCodexを再起動する。`$pixelbanana 64 wandering merchant` で呼び出す。

## 変更履歴

- 2026-12-20: 初回登録
