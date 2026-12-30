---
name: "CreativeField"
genre: "image-gen"
url: "https://github.com/rhymeas/Creativefield"
repo: "rhymeas/Creativefield"
flags: ["unverified"]
risk_notes: "投稿にあるFotoFieldのmagic eraser、selections、アカウント不要、データがローカルに留まる条件はREADMEで確認できない。READMEではWeb版の画像・動画生成に利用者自身のComfy API keyが必要と説明されている。Macアプリでは画像・動画生成を未検証。投稿記載の機能詳細や効果は独立検証されていない。"
stars: 99
forks: 19
open_issues: 1
size_kb: 522578
language: "TypeScript"
created: "2026-10-22"
updated: "2026-12-28"
archived: false
license: "GPL-3.0"
commits_30d: 80
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/dextune/status/2125816823396569439"]
fetched_at: "2026-12-30T06:32:31.424459+00:00"
---

# CreativeField

## 出来ること

- ComfyUIを基盤に、画像・動画・3D制作を行うデスクトップスタジオ。READMEは、画像のアニメーション化、視点変更、再照明、バリエーション生成、背景除去、動画のトリミング、FotoFieldのレイヤー編集、Film Studioのキーフレームや3Dモデル対応を紹介している。これらは作者による機能説明で、独立した動作確認ではない。

## 目的・背景

- 画像・動画・3D制作のための操作パネルからComfyUIワークフローを利用するオープンソースのスタジオ。作者は「自分のコンピューター上」での利用を掲げている。

## 依存関係

- ComfyUIを基盤とする。ソースから実行する場合はNode.js 22以上。各機能で使用するモデル、ノード、メディアにはそれぞれの利用条件があり、READMEはライセンス一覧とNOTICEを参照するよう案内している。

## 実行条件

- ローカルで生成するにはWindows、NVIDIA GPU、ドライバー580以上が必要とREADMEに記載。初期モデル群は約12 GBからで、一部動画モデルは50 GB超の空き容量を要する。Macアプリは起動するが、Macでの画像・動画生成は未検証。Linux版はない。Web版の画像・動画生成には利用者自身のComfy API keyとComfy creditsが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Windows向けリリースを取得して起動し、ツールを選び、文章または入力画像を指定してGenerateを実行する。開発者向けにはNode.js 22以上でソースを用意し、`npm start`で起動する手順がREADMEに記載されている。新しいワークフローは`native-workflows/`内にComfyUI graphの`template.api.json`と`manifest.json`を置いて追加する。

## 変更履歴

- 2026-12-30: 初回登録
