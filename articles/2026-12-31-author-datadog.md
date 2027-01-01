---
name: "Datadog従業員の認証情報漏えいによるパートナーアカウントへの不正アクセス"
genre: "article"
url: "https://siliconangle.com/2026/12/31/datadog-confirms-leaked-employee-credentials-gave-hackers-access-to-partner-accounts/"
published: "2026-12-31"
flags: ["unverified"]
risk_notes: "記事はReutersの報道とDatadogの説明を伝える二次資料。通知先パートナー数と従業員認証情報の漏えい経路は記事でも不明。記事中の株価情報など時点依存の記述は2026年12月31日時点。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2138861469236367513"]
fetched_at: "2027-01-01T06:15:27.124286+00:00"
---

# Datadog従業員の認証情報漏えいによるパートナーアカウントへの不正アクセス

## テーマ

- Datadog従業員の認証情報漏えいをきっかけに、Datadog Partner Networkの一部パートナーアカウントへ不正アクセスがあった事案。

## 著者の主張

- SiliconANGLEは、第三者がDatadogのシステムに保存されていたアプリケーションキーを使ってパートナーのデータへアクセスし、パートナーのAPIキー、組織設定、利用者の氏名とメールアドレスが対象になったと報じる。記事によればDatadogは少数のパートナーに通知し、問題を修正済みで他のシステムや顧客への影響はないと説明した。記事は、APIキーはテレメトリ送信に、アプリケーションキーはAPIキーと併用してアカウントのデータや設定へプログラムからアクセスする用途と説明している。

## 裏取り・注意点

- 記事本文を確認。アクセス遮断と攻撃元IPのブロック、アカウント変更の証拠がなかったことは記事がReuters報道に基づき伝えている。通知を受けたパートナーの数、従業員認証情報が漏れた経緯は不明と記事に明記。Datadogの説明として伝えられた影響範囲・是正状況は、独立した実測として扱わない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- SiliconANGLE, “Datadog confirms leaked employee credentials gave hackers access to partner accounts” (2026-12-31).

## 変更履歴

- 2027-01-01: 初回登録
