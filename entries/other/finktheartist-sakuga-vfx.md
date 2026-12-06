---
name: "Sakuga VFX"
genre: "other"
url: "https://github.com/finktheartist/sakuga-vfx"
repo: "finktheartist/sakuga-vfx"
license: "MIT"
stars: 1481
language: "HTML"
created: "2026-11-15"
updated: "2026-11-28"
forks: 148
open_issues: 5
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 3198
archived: false
flags: ["unverified"]
risk_notes: "作者はheadless Chromiumでの確認を報告していますが、Safari・Firefox・実機スマートフォン・スクリーンリーダーでは未確認と記載しています。エフェクト用canvasは最前面に表示され、モーダルやsticky headerに重なる場合があります。"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/eluchocha/status/2129525200978907497"]
fetched_at: "2026-12-06T13:41:19.126920+00:00"
---

# Sakuga VFX

## 出来ること

- 作者のREADMEによると、クリックや入力などに反応してスプリング動作と描画エフェクトを表示する12種類のカスタム要素を提供します。ボタン、トグル、スライダー、チェックボックス、ラジオ、入力欄、タブ、進捗表示、評価、トースト、ツールチップなどが含まれます。各部品は単一ファイルで、ページ上のcanvasにエフェクトを描画すると説明されています。

## 目的・背景

- 作者は、通常のUIコントロールにアニメ風の動きや描画エフェクトを加える目的で作成したと説明しています。別途、これらの部品を作るためのコーディングエージェント向けworkflowと、制作過程を記録したmaking-of資料もリポジトリに含むとしています。

## 依存関係

- READMEには、利用者側の依存関係はなく、ビルド手順も不要とあります。部品はHTMLのscriptタグで読み込めます。導入例ではshadcn CLIも案内されています。

## 実行条件

- READMEの手順では、リポジトリのフォルダーから `python3 -m http.server 8000` を実行し、ブラウザーでギャラリーを開きます。作者によると、Safari、Firefox、実機スマートフォン、スクリーンリーダーでの確認はまだ行っていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 部品をshadcn CLIで追加する例：`npx shadcn add finktheartist/sakuga-vfx/button`。またはファイルをプロジェクトへコピーし、HTMLで `<script src="button.js"></script>` と `<sakuga-button>Confirm</sakuga-button>` を記述します。属性・プロパティ・イベントは各部品フォルダーのREADMEを参照するよう案内されています。

## 変更履歴

- 2026-12-06: 初回登録
