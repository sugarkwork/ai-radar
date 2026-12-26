---
name: "Auditing Coding Harnesses and Desktop Apps for SSD Wear"
genre: "article"
url: "https://carteakey.dev/blog/auditing-my-fleet-for-ssd-wear/"
published: "2026-12-14"
flags: ["unverified"]
risk_notes: "測定結果は著者の複数環境・異なる稼働時間やワークロードに基づく個別報告で、独立実測ではありません。Hermesの設定変更による削減効果も、記事では変更前後を揃えた比較がなく未確認とされています。記事内に2026-12-19の訂正があり、同じ設定を適用する際はSQLiteの耐障害性への注意と対象アプリの設定を確認してください。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/rS_alonewolf/status/2132812667563684278"]
fetched_at: "2026-12-26T09:53:09.827620+00:00"
---

# Auditing Coding Harnesses and Desktop Apps for SSD Wear

## テーマ

- macOS・LinuxでSSDの累積書き込み量や摩耗、プロセスごとの書き込み、SQLiteの肥大化を調べる方法。著者は複数のコーディングエージェントやデスクトップアプリを自分の環境で監査し、再利用できる監査スクリプトも紹介しています。

## 著者の主張

- 記事では、著者のMac上のAntigravityプロセスが46時間で471.4 GiBを書き込んだこと、Linux上のHermesが2.7日で物理書き込み5.17 GiB・論理書き込み236 MiB（約22.4倍）だったこと、Piが46時間で約14 MBだったことを報告しています。SMARTのData Units Writtenを時間を空けて比較する方法、Linux/macOSのプロセス書き込みを調べるスクリプト、SQLiteのpage_count/freelist_count確認、WAL設定やVACUUMの例を掲載。測定値は著者の環境で得た報告です。

## 裏取り・注意点

- 記事自体にコマンド、設定例、観測方法と、測定値の限界が記載されています。著者はAntigravityの大きな書き込みのうちログ書き換えが占める量を特定できなかったと明記し、Hermesの変更前後の比較もなく設定変更の効果を断定していません。SQLiteのWALでsynchronous=NORMALを使う場合の電源断・クラッシュ時の耐久性についても注意を記載しています。したがって手順を紹介するナレッジ記事として採用し、個別の結果や効果は独立検証済みとして扱いません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文・公開日・手順・著者の測定報告：[Auditing Coding Harnesses and Desktop Apps for SSD Wear](https://carteakey.dev/blog/auditing-my-fleet-for-ssd-wear/)
記事が参照するAntigravityの書き込み報告：[Google Antigravity CLI issue #1641](https://github.com/google-gemini/gemini-cli/issues/1641)
記事が参照するSQLiteの耐久性説明：[SQLite PRAGMA synchronous](https://www.sqlite.org/pragma.html#pragma_synchronous)

## 変更履歴

- 2026-12-26: 初回登録
