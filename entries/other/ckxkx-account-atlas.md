---
name: "账号星图 Atlas"
genre: "other"
url: "https://github.com/Ckxkx/account-atlas"
repo: "Ckxkx/account-atlas"
license: "unknown"
stars: 325
language: "Kotlin"
created: "2026-11-18"
updated: "2027-01-02"
forks: 28
open_issues: 10
commits_30d: 56
commit_cadence: "daily"
commits_90d: 100
size_kb: 15749
archived: false
flags: ["unverified"]
risk_notes: "READMEの説明に基づく登録で、機能の独立した動作確認は未実施です。ライセンスは非商用で、アプリストアへの掲載も禁止されています。v3.0.1以前は公開時点のGPL-3.0が適用されます。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/Ryrenz/status/2126527758108934637"]
fetched_at: "2027-01-02T05:09:42.056958+00:00"
---

# 账号星图 Atlas

## 出来ること

- メールアドレスや電話番号ごとに、登録先のWebサイトやアプリをカード形式で整理し、ID間の関係を図で確認できます。Web版とiOS/Androidアプリがあり、サイト・アプリの候補から複数選択して登録先IDに割り当てられます。並べ替え、削除の取り消し、JSONのインポート/エクスポート、オフライン利用にも対応するとREADMEに記載されています。

## 目的・背景

- メールアドレスや電話番号がどのサイト・アプリに使われているかを一覧し、アカウント情報を整理するためのアプリです。

## 依存関係

- Web版はHTML/CSS/JavaScriptで、READMEでは依存関係なしと説明されています。Android版はKotlinとJetpack Composeを使い、JDK 17とAndroid SDKでビルドします。iOS版はSwiftUIで、ビルドにはmacOSとXcodeが必要です。

## 実行条件

- Web版はブラウザーでオンライン版を開くか、Python 3の簡易HTTPサーバーでローカル起動できます。Android版はAndroid 8.0以降、iOS版はiOS 17以降が対象とREADMEに記載されています。データ形式は3版で共通とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Web版は https://huichen.dev/account-atlas/ を開きます。ローカルで動かす場合はリポジトリのルートで `python3 -m http.server 8080` を実行し、ブラウザーで `http://localhost:8080` を開きます。Android APKはGitHub Releasesから入手してインストールできます。

## 変更履歴

- 2027-01-02: 初回登録
