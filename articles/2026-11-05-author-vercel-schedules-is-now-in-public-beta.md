---
name: "Vercel Schedules is now in public beta"
genre: "article"
url: "https://vercel.com/changelog/vercel-schedules-is-now-in-public-beta"
published: "2026-11-05"
flags: ["unverified"]
risk_notes: "記事はPublic Betaとしての告知。記載内容の実用性・再現性は独立検証していない。料金は記事記載時点の内容。"
type: "article"
added: "2026-12-08"
first_seen: "2026-12-08"
sources: ["https://x.com/DevKazu42/status/2120123199752954233"]
fetched_at: "2026-12-08T04:41:44.014356+00:00"
---

# Vercel Schedules is now in public beta

## テーマ

- Vercel Schedulesを使って、定期または単発のタスクを静的設定または実行時に作成する方法を示すVercel公式告知。

## 著者の主張

- VercelはSchedulesが全プランでPublic Betaになったと告知している。記事では、`vercel.json`にcron式・Function・timezoneを設定し、`schedule/v1beta`トリガーを付けて`@vercel/schedules`の`handleSchedule`で処理する例を掲載。また、`Schedules.create`でQueue topic宛てのスケジュールを実行時に作成する例も示す。Vercelの説明では、トリガー付きFunctionに公開URLはなく、Vercelのスケジュール基盤のみが呼び出せる。Hobbyには月500件の作成と5,000回の実行が含まれ、ProおよびEnterpriseは100万回あたり実行5ドル、作成10ドルからと記載されている。

## 裏取り・注意点

- 公開日と設定例、機能・料金の記載は対象の公式告知で確認。これらはVercelの説明であり、独立した実機検証ではない。記事はPublic Betaとして告知している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Vercel公式告知「Vercel Schedules is now in public beta」(2026-11-05)。https://vercel.com/changelog/vercel-schedules-is-now-in-public-beta

## 変更履歴

- 2026-12-08: 初回登録
