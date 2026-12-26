---
name: "小说写作工具箱（小説執筆ツールキット）"
genre: "prompt-design"
url: "https://github.com/brjs0027-coder/novel-writing-toolkit"
repo: "brjs0027-coder/novel-writing-toolkit"
license: "unknown"
stars: 85
language: "unknown"
created: "2026-12-12"
updated: "2026-12-24"
forks: 8
open_issues: 0
commits_30d: 14
commit_cadence: "weekly"
commits_90d: 14
size_kb: 375
archived: false
flags: ["unverified"]
risk_notes: "ライセンスはGitHub API上で不明。投稿が述べるGeminiでの実践、Astra 6.3との比較、および5本のメモの内容は添付READMEでは確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/tetumemo/status/2133143860331381076"]
fetched_at: "2026-12-26T03:15:17.360328+00:00"
---

# 小说写作工具箱（小説執筆ツールキット）

## 出来ること

- 小説執筆向けのAI用Skillを提供。READMEでは、中国語・日本語の原稿レビュー用ツールで、二つの原文を段落ごとに比較しながら選択・修正すること、修正例から对白・テンポ・語彙の好みを抽出して次章の参考にすることを説明している。

## 目的・背景

- 繰り返し行った文章修正をAIに渡し、書き手の好みを整理して次の章の参考にする用途をREADMEが掲げている。

## 依存関係

- 原稿レビュー用ツールの起動にはPython 3.11以上が必要。READMEではサードパーティ製Pythonライブラリは不要としている。

## 実行条件

- 展開した `manuscript-review` フォルダーで `server.py` を実行する。スマートフォンから使う場合は、PCとスマートフォンを同じ信頼できるWi-Fiに接続する。PCだけで使う場合は起動コマンドに `--local-only` を付ける。

対応言語: READMEは中国語・日本語の原稿レビュー機能と、中文・日本語・英語を対象とする小説翻訳Skillを案内している。レビューUIの言語と入力原稿の対応言語は、記載範囲を区別して扱う必要がある。（出典: https://github.com/brjs0027-coder/novel-writing-toolkit）
日本語対応: 日本語の使い方と日本語説明のSkillを掲載。レビュー画面は簡体字中国語と日本語を切り替え可能とREADMEに記載。翻訳Skillでは日本語を含む言語方向を案内している。（出典: https://github.com/brjs0027-coder/novel-writing-toolkit）

## 最短手順

- ツール箱を展開し、`server.py` がある場所で `python server.py --inbox "./antigravity-inbox"` を実行。Windowsで `python` が見つからない場合は `py`、macOS/Linuxでは通常 `python3` を使う。表示されたPC用リンクを開いて原稿を読み込み、スマートフォン利用時はページのQRコードを読み取る。

## 変更履歴

- 2026-12-26: 初回登録
