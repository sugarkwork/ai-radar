---
name: "Rubber Hose UI"
genre: "other"
url: "https://github.com/finktheartist/rubber-hose-ui"
repo: "finktheartist/rubber-hose-ui"
license: "MIT"
stars: 276
language: "JavaScript"
created: "2026-11-16"
updated: "2026-11-28"
forks: 22
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 3
size_kb: 2804
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/songsong/status/2123955658555052502"]
fetched_at: "2026-12-26T07:32:59.455404+00:00"
---

# Rubber Hose UI

## 出来ること

- ボタン、トグル、スライダー、チェックボックス、ラジオ、入力欄、タブ、進捗、評価、トースト通知、ツールチップの11種類を、カスタム要素として利用できます。READMEによると各コントロールの下に実際のコントロールがあり、キーボード、スクリーンリーダー、フォームに対応する設計です。値を扱う要素はフォーム内でネイティブ要素と同様に動作すると説明されています。

## 目的・背景

- 通常のUIコントロールを、1930年代のラバーホース漫画風のキャラクターとして描くプロジェクトです。絵のレイヤーとコードで描く手足を組み合わせ、各コントロールの動きや反応を表現します。

## 依存関係

- READMEでは各要素が単一ファイルで、依存関係なしと説明されています。利用時にビルド工程は不要です。

## 実行条件

- ギャラリーはリポジトリのフォルダから `python3 -m http.server 8000` で配信して確認できます。要素はshadcn CLIで追加するか、ファイルを手動でコピーし、通常のscriptタグから読み込めます。READMEにはヘッドレスChromiumでの確認済みとの記載がありますが、Safari、Firefox、実機のスマートフォン、スクリーンリーダーでは未確認とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 例として `npx shadcn add finktheartist/rubber-hose-ui/button` でボタン要素を追加し、`<script src="button.js"></script>` と `<hose-button>Confirm</hose-button>` をHTMLに記述します。各要素の属性、プロパティ、イベントは各フォルダのREADMEを参照します。

## 変更履歴

- 2026-12-26: 初回登録
