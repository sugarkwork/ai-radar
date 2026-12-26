---
name: "Video-Gen"
genre: "video-gen"
url: "https://github.com/AltanEsmer/Video-Gen"
flags: ["unverified"]
risk_notes: "投稿にあるAstra 6.3のバージョン表記はREADMEで確認できません。READMEは別途、最初の10秒・720p・無音のSwift fixtureと、Astra 6.3によるタイムライン作成を記述していますが、投稿のデモがそのfixtureかは特定できません。README記載の機能・実行結果は独立実測として扱っていません。"
repo: "AltanEsmer/Video-Gen"
stars: 4
forks: 0
open_issues: 9
size_kb: 13374
language: "Shell"
created: "2026-12-11"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132286957535273202"]
fetched_at: "2026-12-26T20:48:14.958188+00:00"
---

# Video-Gen

## 出来ること

- briefをモーショングラフィックスやスタイライズされた3D映像にするmacOS向けツールです。JSONタイムラインには各ビートのタイトル、秒単位の長さ、モーションを設定でき、タイミングを編集してローカルレンダリングできます。READMEには10秒・720p・無音のSwift fixtureも案内されています。

## 目的・背景

- 編集可能なタイムラインの作成とレンダリングを分け、映像制作の各段階にレビューを設ける構成です。READMEはthree.jsを使う新しい映像制作フローと、独立したlook reviewの要件を説明しています。

## 依存関係

- Esmer Marketのレンダリング手順ではNode 24、FFmpeg、ffprobe、固定バージョンのthree.jsおよびPlaywrightが必要です。ChromiumはPlaywright経由で固定されます。検証にはjqも必要とREADMEにあります。Swift fixtureのレンダリングにはmacOS Command Line Tools for Swift、ffmpeg、ffprobeが必要です。

## 実行条件

- macOS向けです。Esmer Marketの初回セットアップではnpm ciとnpx playwright install chromiumを実行し、その後のレンダリングはオフラインで可能とREADMEに記載されています。各レンダリングにはタイムライン、プロファイル、既存ディレクトリ内の新しい出力先を指定します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Swift fixtureはリポジトリ直下で `./render examples/from-brief-to-video.json from-brief-to-video.mp4` を実行します。README記載のタイムラインは3秒・4秒・3秒の3ビートで、各長さは30fpsのフレーム単位に丸められます。出力は無音の1280×720映像として検証され、既存の出力ファイルは保持されると説明されています。

## 変更履歴

- 2026-12-26: 初回登録
