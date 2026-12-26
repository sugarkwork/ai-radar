---
name: "AI Comic Translation Tool / AI漫画翻訳ツール"
genre: "image-gen"
url: "https://github.com/FURUYAN1234/comic-translation"
repo: "FURUYAN1234/comic-translation"
license: "MIT"
stars: 4
language: "JavaScript"
created: "2026-04-07"
updated: "2026-12-26"
forks: 0
open_issues: 0
commits_30d: 26
commit_cadence: "daily"
commits_90d: 66
size_kb: 13402
archived: false
flags: ["unverified"]
risk_notes: "READMEは実験的ツールと説明しています。機能や翻訳品質の効果はREADME上の説明であり、独立した実測結果は確認していません。API料金や第三者サービスの条件は別途適用されます。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/FURUYAN123456/status/2132882219018727574"]
fetched_at: "2026-12-26T09:28:46.426787+00:00"
---

# AI Comic Translation Tool / AI漫画翻訳ツール

## 出来ること

- 公式READMEは、漫画画像からテキストを抽出して翻訳し、翻訳文字を配置した画像を生成する流れを説明しています。原画・訳文・生成画像を照合する自動査読と、問題が確認された場合に1回修正を試みる機能も記載されています。v2.2.6では保存済み原稿PNGのMCP経由読み込みに対応するとしています。

## 目的・背景

- 漫画の翻訳、写植、リドローにかかる作業の自動化を目的とする実験的ツールとREADMEに記載されています。

## 依存関係

- READMEによると、AI API機能にはインターネット接続と選択した事業者のAPIキーが必要です。OpenAI・GeminiのAPI利用料は別途かかります。

## 実行条件

- README記載のWindows用ローカルアプリは、ZIP全体を展開してstart_comic_translation.batを起動します。初回起動時にNode.js、アプリ依存関係、MCP接続用ビルドを準備すると説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のWindows手順は、ローカルアプリZIPをダウンロードして全体を展開し、start_comic_translation.batをダブルクリックすることです。アプリが表示されるまで起動したバッチを閉じず、AI API機能を使う場合はインターネット接続と利用する事業者のAPIキーを用意します。

## 変更履歴

- 2026-12-26: 初回登録
