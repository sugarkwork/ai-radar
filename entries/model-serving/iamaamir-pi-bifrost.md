---
name: "Pi-Bifrost"
genre: "model-serving"
url: "https://github.com/iamaamir/pi-bifrost"
repo: "iamaamir/pi-bifrost"
license: "MIT"
stars: 84
language: "TypeScript"
created: "2026-07-25"
updated: "2026-12-13"
forks: 9
open_issues: 181
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 10708
archived: false
flags: ["unverified"]
risk_notes: "分類器は既定で有効で、キャッシュにはプロンプト由来の簡略化された語句と選択ティアが保存される。キャッシュに一致する判断がない場合、分類器へプロンプトが送られる。選択した生成プロバイダーにもプロンプトが送信される。モデルのプローブはクレジットを消費したりレート制限に達したりする場合がある。"
type: "repo"
added: "2026-12-13"
first_seen: "2026-12-13"
sources: ["https://x.com/GitTrend0x/status/2121498390328398194"]
fetched_at: "2026-12-13T23:26:52.445291+00:00"
---

# Pi-Bifrost

## 出来ること

- Pi-Bifrostは、利用者が許可したモデル群から各メッセージに適したモデルを選ぶルーター。ティアは `quick` や `general` などのモデルグループで、分類器は追加のAI呼び出しでティアを選ぶ。設定済みモデル一覧が選択範囲を制限する。Piを動かさずにルーターSDKとして使う方法もある。

## 目的・背景

- モデルを手動で選び直す手間を減らすことを目的としてREADMEに記載。

## 依存関係

- Piで使う場合は、インストール前にPi上でモデルプロバイダーへ接続・サインインする。ルーターSDKの既定経路はPi、APIキー、ネットワーク接続なしで利用可能とREADMEに記載。

## 実行条件

- README記載の導入手順はPiで `pi install npm:pi-bifrost` を実行する。初回メッセージ前に設定がなければPiのカタログから暫定モデル一覧を読み込み、バックグラウンドでモデルアクセスを確認し、成功したプールを `.pi/bifrost.json` に保存する。プローブはプロバイダーへの小さなリクエストを送り、クレジット消費やレート制限の可能性がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Piでモデルプロバイダーに接続・サインインし、`pi install npm:pi-bifrost` を実行する。
2. Piの `/model` ピッカーで `bifrost/auto` を選び、自動ルーティングを有効にする。
3. 必要なら既存設定に `default` と `models` のティア別モデル一覧を設定する。例: `{"default":"general","models":{"quick":["provider/fast-model"],"general":["provider/general-model"]}}`。例示IDはPiで利用できるモデルIDに置き換える。
4. `/bifrost inspect` または `/bifrost debug` でモデル一覧と状態を確認する。`/bifrost classifier off` は現在のPiセッションで分類器呼び出しを無効にする。

## 変更履歴

- 2026-12-13: 初回登録
