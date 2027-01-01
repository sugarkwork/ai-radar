---
name: "family-migration-story"
genre: "coding-agent"
url: "https://github.com/f/family-migration-story"
repo: "f/family-migration-story"
license: "MIT"
stars: 391
language: "Python"
created: "2026-11-26"
updated: "2026-12-30"
forks: 46
open_issues: 8
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 4380
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/TiagerBao/status/2126219443785408819"]
fetched_at: "2027-01-01T04:24:10.637631+00:00"
---

# family-migration-story

## 出来ること

- READMEによると、PDF・GEDCOM・手入力の家系情報から、出典と信頼度を付けた調査ファイル、HTMLレポート、Remotionによる地図動画を作成します。動画では移住経路、時代の写真、音声解説を扱うと説明されています。READMEは、未確認の家族の話を「家族の語り」などの区分で示す例も掲載しています。

## 目的・背景

- 家族の系譜を手がかりに、各居住地の歴史を調べ、出典付きの報告書や移住の物語としてまとめるためのClaude Code用skill・pluginです。

## 依存関係

- README記載の要件は、全体で最新のClaude CodeとWeb検索。e-Devlet PDFの読み込みにuv、調査・レポートにPython 3.10以上（標準ライブラリのみ）、動画生成にNode.js 20以上、ffmpeg/ffprobe、uv、約5 GBの空き容量です。動画用モデルとRemotionのブラウザーは初回にダウンロードされると記載されています。

## 実行条件

- READMEではmacOSで開発・試用したと説明しています。動画の音声合成はトルコ語で yazgi-tts を使用し、トルコ語以外ではmacOS内蔵音声（say）を使うとの記載です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のplugin導入手順は、Claude Codeで `claude plugin marketplace add f/family-migration-story`、続けて `claude plugin install family-migration-story@family-migration-story` を実行し、再起動または `/reload-plugins` を行う方法です。家系情報を渡して調査・レポート・動画の希望を伝え、skillを直接呼ぶ場合は `/family-migration-story` を入力します。

## 変更履歴

- 2027-01-01: 初回登録
