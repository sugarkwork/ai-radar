---
name: "OCO-Serverのデプロイルール権限チェック不備（GHSA-x23j-pmvw-x9gj）"
genre: "article"
url: "https://github.com/schorschii/OCO-Server/security/advisories/GHSA-x23j-pmvw-x9gj"
published: "2026-12-16"
flags: ["unverified"]
risk_notes: "投稿本文は公開日を12月26日としているが、アドバイザリ上の公開日は2026-12-16。日付に食い違いがある。再現結果や影響の記述はアドバイザリ著者の報告であり、ここでは独立に実機検証していない。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2136771486673424434"]
fetched_at: "2026-12-26T17:01:02.483216+00:00"
---

# OCO-Serverのデプロイルール権限チェック不備（GHSA-x23j-pmvw-x9gj）

## テーマ

- OCO-Serverのデプロイルール作成・編集で、対象コンピューターやパッケージへの個別のdeploy権限が確認されず、グループへのwrite権限だけで配布ルールを作成できる権限不備。

## 著者の主張

- アドバイザリは、制限付きユーザーが本来deploy権限を持たないコンピューターにもパッケージを配布でき、パッケージの手順が対象端末上でroot/SYSTEM権限により実行され得ると説明している。著者はv1.2.3とv1.2.4でテストしたと報告。影響バージョンは<=1.2.4、修正版は1.3.0。

## 裏取り・注意点

- アドバイザリ本文には、通常のジョブ作成では拒否される一方、デプロイルール経由では受理される再現手順と出力が掲載されている。これはアドバイザリ著者の検証報告であり、独立実測ではない。投稿本文の公開日（12月26日）と、アドバイザリに表示された公開日（2026-12-16）は一致しない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 作者 schorschii の GitHub Security Advisory: https://github.com/schorschii/OCO-Server/security/advisories/GHSA-x23j-pmvw-x9gj

## 変更履歴

- 2026-12-26: 初回登録
