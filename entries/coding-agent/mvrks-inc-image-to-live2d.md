---
name: "image-to-live2d"
genre: "coding-agent"
url: "https://github.com/mvrks-inc/image-to-live2d"
repo: "mvrks-inc/image-to-live2d"
license: "Apache-2.0"
stars: 54
language: "Python"
created: "2026-12-15"
updated: "2026-12-16"
forks: 5
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 5498
archived: false
flags: ["unverified"]
risk_notes: "プレビュー版。README記載では、立ち絵によって仕上がりにばらつきがあり、表情や動きに不自然な部分が残る場合がある。Intel MacとLinux arm64は準備に対応するとされるが動作未確認。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2133124997485129974"]
fetched_at: "2026-12-26T03:40:18.051588+00:00"
---

# image-to-live2d

## 出来ること

- 立ち絵をパーツに分け、隠れていた部分を描き足して、顔の向き、腕と指、髪の揺れ、口パク、瞬きを付けたLive2Dモデルを作成し、Cubismランタイム形式で出力する。表情・動作・演技はモデルによって利用できる内容が異なる。ブラウザビューアではボタンやスライダーで確認・調整できる。

## 目的・背景

- CodexやClaude CodeなどのAIエージェント向けに、立ち絵1枚からLive2Dモデルを作る非公式スキルとして公開されている。READMEはプレビュー版と説明し、絵によって仕上がりにばらつきがあり、不自然な表情や動きが残る場合があるとしている。

## 依存関係

- Cubism SDK for Nativeが必要。ブラウザビューアを使う場合はCubism SDK for Webも必要。C++17対応コンパイラを使い、モデル作成と試写時にC++プログラムをビルドする。画像生成AIは見本画像の作成に使い、エージェント側に画像生成機能がない場合はOpenAIまたはGeminiのAPIキー、または手持ちの画像生成AIで作った画像を利用できる。

## 実行条件

- README記載の対象はmacOS、glibc版Linux、Windows 11（PowerShellまたはWSL 2）。動作確認済みとしてmacOS（Appleシリコン）、Linux（x86_64）、Windows 11 x64のPowerShellで準備と試写までを挙げている。musl版Linux（Alpineなど）は非対応。Windows PowerShellではPython 3.12以上（x64）とMSYS2 UCRT64が必要。Linux・WSL 2では準備にcurlまたはwgetを使う。

対応言語: README本文と操作例は日本語。ビューアの画面表示は日本語・英語を切り替え可能。モデル生成機能の自然言語対応範囲はREADMEに明記なし。（出典: https://github.com/mvrks-inc/image-to-live2d）
日本語対応: READMEと操作例は日本語で、ビューア表示も日本語に切り替え可能。エージェントへの日本語指示例が掲載されている。（出典: https://github.com/mvrks-inc/image-to-live2d）

## 最短手順

- スキルをCodexまたはClaude Codeのプラグインとして導入し、Cubism SDK for Nativeをダウンロードして「ダウンロード」フォルダに置く。必要に応じてCubism SDK for Webも置き、画像生成AIの準備を行う。作業フォルダに立ち絵を置き、エージェントに「image-to-live2d のスキルで、chara.png を Live2D モデルにして。」のように依頼する。出力ZIPは `work/delivery/*-model.zip`、試写動画とビューアは `work/review-01/` に作成される。

## 変更履歴

- 2026-12-26: 初回登録
