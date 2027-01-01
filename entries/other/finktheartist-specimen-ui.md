---
name: "Specimen UI"
genre: "other"
url: "https://github.com/finktheartist/specimen-ui"
repo: "finktheartist/specimen-ui"
stars: 7
forks: 2
open_issues: 0
size_kb: 1523
language: "JavaScript"
created: "2026-12-27"
updated: "2026-12-27"
archived: false
license: "MIT"
commits_30d: 4
commits_90d: 4
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/CY160909/status/2137741646401786356"]
fetched_at: "2027-01-01T05:15:18.327924+00:00"
---

# Specimen UI

## 出来ること

- トグル、スライダー、チェックボックス、長押し削除、パスワード欄、ローディング表示、タブ、数量入力、パターンロック、Like、録音、2軸パッドの12種類を提供。各コントロールに写実風とアニメ風の表示があり、同じ動きをする。各フォルダーのREADMEに属性・プロパティ・イベントの説明がある。

## 目的・背景

- 白いトレイと黒いタール状の表現を使い、コントロールの状態や操作を動きで表すUI素材。READMEでは、表示中のタールの総量を一定に保ち、トグルやスライダーなどの値に応じて形状を変える設計としている。作成ルール、共有コア、starter.htmlを含むSkillも提供されている。

## 依存関係

- 各コントロールは単一ファイルのカスタム要素で、描画と音声をファイル内に含む。READMEでは利用時の依存関係とビルド手順は不要としている。WebGL 2が使えない場合は平面的に描画する。

## 実行条件

- ギャラリーはフォルダーから `python3 -m http.server 8000` で配信してブラウザーで開ける。コントロールは通常のscriptタグで読み込み可能。READMEが記載する動作確認環境はヘッドレスChromiumで、Safari、Firefox、実機のスマートフォン、スクリーンリーダーでは未試行。テストと静止画生成にはNode 22とChromeが必要で、静止画生成にはImageMagickも必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- shadcn CLIで例として `npx shadcn add finktheartist/specimen-ui/toggle` を実行し、追加されたファイルをscriptタグで読み込んで `<specimen-toggle label="Lights" name="lights"></specimen-toggle>` のように配置する。ファイルを手動でコピーする方法もREADMEに記載。Skillは `npx skills add finktheartist/specimen-ui` で追加できる。

## 変更履歴

- 2027-01-01: 初回登録
