---
name: "Blueprint"
genre: "coding-agent"
url: "https://github.com/intincrab/blueprint"
flags: ["unverified"]
risk_notes: "日本語キャプションの対応状況とOS別の動作条件はREADMEから確認できない。HTML埋め込み例のJSONには省略記号があり、そのままでは使用できない。"
repo: "intincrab/blueprint"
stars: 162
forks: 16
open_issues: 0
size_kb: 1664
language: "JavaScript"
created: "2026-11-17"
updated: "2026-12-15"
archived: false
license: "MIT"
commits_30d: 12
commits_90d: 41
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136235724068491330"]
fetched_at: "2026-12-25T05:11:19.210431+00:00"
---

# Blueprint

## 出来ること

- 技術的な題材を番号付きの部品図と短い説明文で段階的に表示する。単独HTMLまたは blueprint-scene 要素として出力できるとREADMEは説明している。Playgroundでは例のシーンをJSONで編集し、プレビューとHTMLダウンロードができる。

## 目的・背景

- キャッシュやイベントループなどの仕組みを、原因と結果の連鎖に沿って図示する。READMEには小規模な例とカメラ移動を含む複雑な例が掲載されている。

## 依存関係

- Node.js 18以降が必要。Playwright 1.56.1とChromiumはブラウザーでの確認やGIF・MP4・PNG書き出しに使用する。lintとページ生成はNode.jsのみで行える。

## 実行条件

- 生成用スキルはClaude Code向け。ブラウザー処理では既存のChromiumを BLUEPRINT_CHROMIUM で指定できる。HTMLへの埋め込みはスクリプトとシーンデータで行い、別ファイルのシーンはランタイムの後に読み込む。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npx skills add intincrab/blueprint で導入し、Claude Codeで /blueprint how a cache works と入力する。書き出しやブラウザー確認が必要なら、スキルのディレクトリで npm i と npx playwright install chromium を実行する。

## 変更履歴

- 2026-12-25: 初回登録
