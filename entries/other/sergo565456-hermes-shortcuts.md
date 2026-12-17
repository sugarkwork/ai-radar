---
name: "hermes-shortcuts"
genre: "other"
url: "https://github.com/sergo565456/hermes-shortcuts"
repo: "sergo565456/hermes-shortcuts"
license: "MIT"
stars: 24
language: "Python"
created: "2026-11-11"
updated: "2026-12-17"
forks: 0
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 17
size_kb: 391
archived: false
flags: ["unverified"]
risk_notes: "投稿が述べるAndroid HTTP Shortcuts、レシート撮影、到着・アラーム停止による自動実行などの詳細は、提供されたREADME抜粋では確認できない。抜粋が途中で終わっているため、READMEの未提示部分の仕様も未確認。"
type: "repo"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/GitTrend0x/status/2121815476053402023"]
fetched_at: "2026-12-17T10:16:03.958222+00:00"
---

# hermes-shortcuts

## 出来ること

- 公式READMEは、Hermes Agent向けのトークン保護されたHTTPエンドポイントを追加し、iOSショートカットから共有したリンク・文章等の処理やSiriでの質問を行う機能を説明している。回答の表示先や処理内容はアクション設定により異なる。READMEは、v0.3で許可リスト登録済みショートカットの実行依頼と、選択して有効化したヘルス・カレンダー・位置情報スナップショットの受信機能も追加されたと説明する。

## 目的・背景

- READMEは、iOSショートカットやAndroid HTTP Shortcutsからスマートフォン経由でHermesを利用するためのプラグインとして説明している。一般的なwebhook adapterはiOSショートカットで計算できないHMAC署名を要求するため、スマートフォン向けにベアラートークン、ファイル・写真アップロード、Siri向け同期応答などを用意したとしている。

## 依存関係

- READMEの手順ではHermes gatewayとプラグインCLIを使用する。iPhone連携にはiCloud Drive内のShortcutsフォルダ、Hermes Setupおよび利用するiOSショートカットが必要。スマートフォンから接続するにはHTTPSトンネルまたはリバースプロキシを用意する。その他の依存関係は提供されたREADME抜粋からは確認できない。

## 実行条件

- READMEは、HTTPリスナーが既定で127.0.0.1にバインドすると説明している。スマートフォンから利用するにはHTTPSトンネルまたはリバースプロキシが必要。プラグインの有効化、SHORTCUTS_TOKENとSHORTCUTS_ALLOWED_USERSの設定、gatewayの再起動が必要。トークンは32文字以上の強いランダム値を使うよう案内されている。

対応言語: Siriの音声質問・応答はREADMEで説明されている。保存指示の音声認識例として英語またはロシア語が明記される。その他の入力・出力言語の対応範囲は不明。（出典: https://github.com/sergo565456/hermes-shortcuts）
日本語対応: 日本語対応の明示は、提供されたREADME抜粋では確認できない。（出典: https://github.com/sergo565456/hermes-shortcuts）

## 最短手順

- README記載のiPhone向け手順：1) HermesのプラグインCLIで`hermes plugins install sergo565456/hermes-shortcuts`、`hermes plugins enable hermes-shortcuts`を実行する。2) 強いランダム値を`SHORTCUTS_TOKEN`に設定し、`SHORTCUTS_ALLOWED_USERS`を`owner`に設定してgatewayを再起動する。3) HTTPSトンネルを用意し、サーバーで`hermes shortcuts pair`を実行する。4) iPhoneにHermes Setupを導入して端末上のQRコードを読み取る。5) README記載のAsk HermesやHermesショートカットを導入する。READMEはQRにサーバーURLとトークンが含まれるため、共有・スクリーンショットを避けるよう注意している。

## 変更履歴

- 2026-12-17: 初回登録
