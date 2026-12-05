---
name: "新概念英语全四册在线点读系统"
genre: "other"
url: "https://github.com/iChochy/NCE"
repo: "iChochy/NCE"
flags: ["unverified"]
risk_notes: "字幕はGemini AI生成で誤りがあり得るとREADMEに記載されています。音声は別リポジトリ由来で、READMEは権利を保有しないと説明しています。"
stars: 4509
forks: 779
open_issues: 3
size_kb: 428
language: "JavaScript"
created: "2025-09-24"
updated: "2026-10-27"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 4
commit_cadence: "monthly"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/bkdgiffug/status/2119724177007714786"]
fetched_at: "2026-11-24T03:31:56.123069+00:00"
---

# 新概念英语全四册在线点读系统

> 出典の確認日時: 2026-11-24 03:31 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEによると、新概念英語全4冊の教材をブラウザーで利用できます。課文音声の再生、文単位の再生、中英対照字幕に対応すると説明されています。独自教材を登録する仕組みもあり、book.json、MP3、LRCを用意して接続できます。

## 目的・背景

- READMEでは、いつでも英語を自習できるオンライン点読システムとして紹介されています。字幕はGemini AIで生成し、誤りがあり得ると作者が説明しています。

## 依存関係

- READMEの説明では、フロントエンドはHTML、CSS、JavaScriptによる静的実装です。教材リソースはbook.json、MP3音声、LRC歌詞で構成されます。独自教材を別サーバーに置く場合、そのサーバーでCORSヘッダーを返す必要があります。

## 実行条件

- READMEによるとインストール不要で、ブラウザーから利用します。独自教材を追加する場合は、CORSに対応した静的サーバーに教材ファイルを配置し、data.jsonのbooks配列に登録します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の独自教材の接続手順：book.json、MP3、LRCを用意してCORS対応の静的サーバーに配置し、プレイヤーのdata.jsonに教材のtitleとpathを追加します。プレイヤーのURL末尾に「#教材キー」を付けてアクセスします。

## 変更履歴

- 2026-12-05: 初回登録
