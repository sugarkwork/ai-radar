---
name: "langfix"
genre: "other"
url: "https://github.com/Druadach/langfix"
flags: ["unverified"]
risk_notes: "unverified。実用・再現性は未確認。READMEによるとAPIキーは既定で平文保存される。環境変数による指定が可能。"
repo: "Druadach/langfix"
stars: 0
forks: 0
open_issues: 0
size_kb: 1408
language: "Rust"
created: "2026-12-22"
updated: "2026-12-23"
archived: false
license: "MIT"
commits_30d: 66
commits_90d: 66
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/fanfankp/status/2135738065385578501"]
fetched_at: "2026-12-23T22:27:29.385098+00:00"
---

# langfix

## 出来ること

- 選択した文章の文法、綴り、語の組み合わせ、明らかな句読点の誤りを校正し、変更理由を表示する。1回につき最大1,500文字。表現の推敲、翻訳、カスタムプロンプト、確認画面を省く置換も設定できる。

## 目的・背景

- 作者は、Windowsの任意のアプリで文章を選択し、ホットキーから校正する用途を説明している。選択取得や貼り戻しに対応しないアプリでは失敗する場合がある。

## 依存関係

- 配布exeはWindowsのシステムDLLのみを使用するとREADMEに記載。校正にはOpenAI互換APIのURL、APIキー、モデルの設定が必要。ソースビルドにはRustのCargoを使用し、クロスビルドではMinGW等を導入する。

## 実行条件

- Windows 10/11 x64向け。選択した文章はホットキー操作時にAPIへ送信される。APIキーの平文保存を避けるには設定のapi_keyを空にし、LANGFIX_API_KEYを指定する。複雑な文字組みの一部は画面表示が崩れる場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. langfix.exeを起動し、設定画面でAPI URL、API Key、Modelを指定する。
2. 文章を選択してCtrl+Alt+Gを押す。
3. 修正内容と理由を確認し、Ctrl+HまたはReplaceで置換する。Copyで修正文をコピーできる。

## 変更履歴

- 2026-12-23: 初回登録
