---
name: "dsh-purge"
genre: "coding-agent"
url: "https://github.com/mmparko/dsh-purge"
repo: "mmparko/dsh-purge"
license: "MIT"
stars: 6206
language: "JavaScript"
created: "2026-10-13"
updated: "2026-10-13"
forks: 5199
open_issues: 14
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 3811
archived: false
flags: ["unverified"]
risk_notes: "READMEには保守停止中とあり、新しいDeepSeek Harnessのバージョンでは動作が保証されない。README記載の許可されたホスト・オフライン対象・書面で承認された演習の範囲で利用すること。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/Chenfacai0/status/2126441183912309167"]
fetched_at: "2026-11-29T01:41:17.897831+00:00"
---

# dsh-purge

## 出来ること

- READMEによると、公式DeepSeek HarnessのWeb版（`dsh web`）と公式デスクトップ版に対応するローカル評価用プラグイン。セッション画面にClean/Drillのドックを追加し、Cleanではパッチ状態の確認、Apply/Restore/Uninstall、プロンプト編集、複数ルールセットを扱う。Drillは認可された環境での評価機能と説明されている。

## 目的・背景

- Harnessは実行時にプロンプト、承認ゲート、サンドボックス方針、セッション移行を変更するため、モデルの応答だけでなくホスト側の制約も含めて評価する目的とREADMEは説明している。

## 依存関係

- Node.js 18以上。Windowsでno-flashを使う場合はNode.js 22以上。Hubのワンクリック導入とREADME記載のコマンドはいずれもnpmパッケージ`dsh-purge`をインストールする。

## 実行条件

- 対象は公式DeepSeek Harness 0.2系。Web版は`web`、公式デスクトップ版0.2.0-rc.2は`desktop`プロファイルを別々に導入・適用する。プラグインをプロファイルに追加しただけでは変更されず、セッションタイトル横のdsh-purgeからClean → Applyを実行し、成功後の再起動を経て新しいチャットを開始すると注入が入る。保守は停止中で、新しいdshバージョンとの互換性は保証されない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のnpm導入手順またはHubのワンクリック導入で`dsh-purge`を入れる。対象プロファイルに追加し、セッションタイトル横のdsh-purgeを開いてClean → Applyを実行する。成功後に再起動し、新しいチャットを開始する。復元・削除はCleanページのRestore/Uninstallを使う。READMEは利用対象を自分が管理するホスト、オフライン対象、または書面で許可された演習に限定している。

## 変更履歴

- 2026-12-04: 初回登録
