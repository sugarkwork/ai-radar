---
name: "Lyrimuse"
genre: "other"
url: "https://github.com/Yudaotor/lyrimuse"
repo: "Yudaotor/lyrimuse"
license: "GPL-3.0"
stars: 626
language: "Swift"
created: "2026-07-10"
updated: "2026-12-27"
forks: 44
open_issues: 34
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 329882
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/fhwofjow51260/status/2131000894892417151"]
fetched_at: "2026-12-28T01:57:50.454046+00:00"
---

# Lyrimuse

## 出来ること

- macOSのメニューバーに常駐し、再生中の曲に合わせて歌詞を単語単位でハイライトする。歌詞は常時手前のフローティング表示、メニューバー、ノッチ下のDynamic-Island風カプセル、Touch Bar、歌詞ウィンドウに表示できる。READMEでは30プレーヤーと18の歌詞ソースへの対応を説明し、翻訳・ローマ字表記、Last.fmの再生履歴記録機能も挙げている。これらはREADMEに記載された機能で、独立した実機検証は行っていない。

## 目的・背景

- READMEは、Mac向けのデスクトップ歌詞アプリとして紹介し、LyricsXからの移行候補として機能や対応プレーヤーを説明している。

## 依存関係

- README記載の導入方法はHomebrew tap経由のcaskインストール。ソースからビルドする場合の依存関係は、提供されたREADME本文から確認できない。

## 実行条件

- README記載の対応OSはmacOS 14以降で、Apple SiliconとIntelに対応。Homebrewを使うインストール手順が掲載されている。

対応言語: READMEの案内では、英語、簡体字中国語、繁体字中国語、日本語、韓国語、スペイン語、フランス語、ドイツ語、イタリア語、ブラジルポルトガル語、ベトナム語、ロシア語、ウクライナ語、タイ語、トルコ語、ヒンディー語、インドネシア語のREADMEが用意されている。これはREADMEの言語であり、アプリ機能の対応言語を示す根拠ではない。（出典: https://github.com/Yudaotor/lyrimuse）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の手順: `brew tap yudaotor/lyrimuse`、初回のみ `brew trust --cask yudaotor/lyrimuse/lyrimuse`、続けて `brew install --cask lyrimuse`。READMEでは最新リリースを手動で取得する方法も案内している。

## 変更履歴

- 2026-12-28: 初回登録
