---
name: "anime-body"
genre: "other"
url: "https://github.com/aigamedev916/anime-body"
repo: "aigamedev916/anime-body"
license: "Apache-2.0"
stars: 151
language: "Rust"
created: "2026-12-27"
updated: "2026-12-27"
forks: 22
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 184
archived: false
flags: ["unverified"]
risk_notes: "モデルデータはコードと別条件です。作品での商用利用・改変は可能ですが、モデル単体での配布・販売は禁止され、公開作品にはクレジットが必要です。Unity、VRChat、Chromium以外のブラウザーでの動作は未確認とREADMEに記載されています。深く曲げたポーズでは皮膚が一部めり込む既知の制限があります。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/studio_yebisu/status/2137209289119027333"]
fetched_at: "2026-12-28T05:35:03.244795+00:00"
---

# anime-body

## 出来ること

- 身長、各部位の周径、顔幅などの数値からアニメ調の3D人体モデルを生成する。READMEによると、モデルにはボーン、表情、テクスチャが含まれ、数値を変えて体型や顔を調整できる。同じ数値からは同じモデルが生成される。GLBとVRM 1.0で保存できる。

## 目的・背景

- 数値パラメーターで人体形状を生成し、ゲームや動画などの作品に利用できるようにするプロジェクト。READMEでは現行版の標準モデルは女性で、男性モデルは今後の予定としている。髪と服は含まれない。

## 依存関係

- ブラウザーのサンプルページはRust不要で、リリースからbody_gen.binとbody_convert.wasmを配置して利用する。READMEの例ではPython 3の静的ファイルサーバーを使うが、他の静的ファイルサーバーも利用可能。Rustから変換例を実行する場合はRustが必要。

## 実行条件

- ブラウザーではindex.htmlを直接開かず、静的ファイルサーバー経由で開く。コードから利用する場合、ライブラリーと同じバージョンのbody_gen.binが必要。現時点でChromium以外のブラウザー、およびUnityやVRChatでの動作は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: ブラウザー画面は英語と日本語に切り替え可能。ライブラリーのエラーメッセージは英語。（出典: https://github.com/aigamedev916/anime-body）

## 最短手順

- ブラウザーで試すには、v0.1.0リリースからbody_gen.binとbody_convert.wasmを取得し、web/lib/に置いてwebディレクトリーで静的ファイルサーバーを起動する。RustでGLBとVRMを出力する例は、body_convertディレクトリーで `cargo run --release --example convert -- ../body_gen.bin out height_cm=165 waist_cm=52`。README記載の例ではout.glbとout.vrmが生成される。

## 変更履歴

- 2026-12-28: 初回登録
