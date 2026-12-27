---
name: "PixelQuest Studio"
genre: "other"
url: "https://github.com/belubruh123/PixelQuest-Studio"
repo: "belubruh123/PixelQuest-Studio"
license: "MIT"
stars: 2
language: "Rust"
created: "2026-12-24"
updated: "2026-12-24"
forks: 0
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 4614
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・対応先・操作手順は作者の説明に基づき、独立した動作確認は未実施。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2137128794796482860"]
fetched_at: "2026-12-27T13:32:08.306700+00:00"
---

# PixelQuest Studio

## 出来ること

- Game Boy風のピクセルアートRPGを作るエディタ兼エンジン。マップやスプライトを描き、人物・ドア・宝箱などのオブジェクトを配置できる。イベントはブロックで組み立てられ、同じ内容をJavaScript表示に切り替えられる。READMEはWindows/macOSのプログラム、ウェブサイト、Android/iPhoneアプリ向けの出力を案内している。

## 目的・背景

- コードを書かずにRPGを作れる小規模でシンプルなツールとして紹介されている。必要に応じてブロックやJavaScriptでイベントを拡張する構成。

## 依存関係

- READMEの実行手順ではRustが必要。WindowsではRustインストーラーが案内するC++ビルドツールも必要と記載。

## 実行条件

- READMEの手順は、プロジェクトをダウンロードまたはcloneし、Rustを用意してフォルダー内の端末から `cargo run --release` を実行する方法。macOSでも同じコマンドと説明されている。macOS向けZIPには起動用ファイルがあり、必要なものを取得してアプリをビルド・起動すると記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの「Your first game in 10 minutes」では、Playで起動、Mapタブでタイルを配置、Objectsツールで人物を追加、New mapとDoorで室内マップへ接続、Spritesタブで絵を描き、Gameタブから出力先を選ぶ流れを案内している。Storyタブでは会話やイベントを作成できる。

## 変更履歴

- 2026-12-27: 初回登録
