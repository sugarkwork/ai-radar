---
name: "DSH Harbor"
genre: "other"
url: "https://github.com/ZSeven-W/dsh-harbor"
repo: "ZSeven-W/dsh-harbor"
stars: 30
forks: 1
open_issues: 0
size_kb: 20814
language: "JavaScript"
created: "2026-08-22"
updated: "2026-11-22"
archived: false
license: "MIT"
commits_30d: 60
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/FiniYang/status/2119443830038831384"]
fetched_at: "2026-11-22T13:21:37.055595+00:00"
---

# DSH Harbor

> 出典の確認日時: 2026-11-22 13:21 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- DSHに導入済みのサードパーティープラグインをプロファイル横断でスキャンし、固定された13種類の能力情報を記録します。プラグインの宣言と検出結果の差、実行時のツール・プロバイダー・ルートの帰属、同一プロファイル内の競合、バージョン差、前回スキャンからの変更を確認できます。アップグレード前には対象DSHバージョンに対するプラグインのエントリー読み込みや設定値を検査します。READMEは、エントリー読み込み確認では有効化・設定・ツール・デバイスまでは検証しないと説明しています。

## 目的・背景

- READMEによると、DSHプラグインはホストのNode環境で動作し、DSHと同じローカル権限を持ちます。Harborは安全性をスコアやバッジで示すのではなく、インストール状況、プラグインの宣言、コードや実行中ホストから得た情報、競合、変更を根拠付きで記録することを目的としています。

## 依存関係

- READMEに記載されたnpmパッケージ名は `@zseven-w/dsh-harbor` です。ホスト上での検査対象はDeepSeek Harness（DSH）プラグインです。アップグレード前検査でNodeのresolve hookを使う場合はNode.js 20.6以上が必要です。

## 実行条件

- 通常のスキャンはオフラインが既定です。READMEによると、更新確認やアップグレード前検査など、明示的に指定した操作ではレジストリに接続します。アップグレード前検査は対象DSHを専用キャッシュにインストールし、各プラグインのサーバーエントリーを子プロセスで読み込みます。READMEはDSH 0.1.5-rc.2でテストしたと記載しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例：`harbor preflight --list` で候補バージョン等を一覧し、`harbor preflight --dsh 0.1.5-rc.2` のように対象バージョンを指定して検査します。結果をJSONで得るには `harbor preflight --dsh 0.1.5-rc.2 --json` を使います。

## 変更履歴

- 2026-12-05: 初回登録
