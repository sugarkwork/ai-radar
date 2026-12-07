---
name: "BleepingComputer: Hackers use AntiFox AI agents in AWS credential-theft attacks"
genre: "article"
url: "https://www.bleepingcomputer.com/news/security/hackers-use-antifox-ai-agents-in-aws-credential-theft-attacks/"
published: "2026-11-11"
flags: ["unverified"]
risk_notes: "攻撃事例とAPI要求数は記事がArctic Wolfの研究者に帰属させた観測であり、独立した再現・実測ではない。記事の更新でAmazonはAWSサービスは侵害されておらず、顧客の侵害されたアプリケーションから取得された認証情報でAWSアカウントにアクセスしたと説明している。"
type: "article"
added: "2026-12-07"
first_seen: "2026-12-07"
sources: ["https://x.com/mingzi206/status/2120889929148604756"]
fetched_at: "2026-12-07T18:39:11+00:00"
---

# BleepingComputer: Hackers use AntiFox AI agents in AWS credential-theft attacks

## テーマ

- AntiFox関連インフラを使ったWebサービスおよびAWS環境への攻撃事例と、防御者向けの調査・認証情報対応。

## 著者の主張

- BleepingComputerは、Arctic Wolfの研究者がAlibaba Cloud上のAntiFox関連インフラと、盗まれた有効なAWS認証情報による活動を観測したと報じている。記事によると、ある侵入では複数のIAMユーザーやEC2ロールを切り替え、約30分に数百回のAPI要求を行い、一部で本番環境の秘密情報を取得した。別の事例ではS3オブジェクトの読み取り、コピー、削除があったという。記事が紹介する防御者向けの手がかりは、IISウェブシェル活動と不審なAWSアクセスの相関、拒否が続く中で成功したAPI呼び出しの確認、影響を受けたセッション・キーの失効、および露出した認証情報のローテーション。

## 裏取り・注意点

- 攻撃の観測内容とAPI要求数は、記事がArctic Wolfの研究者に帰属させている報告であり、独立検証した結果ではない。記事更新でAmazonは、AWSサービスは設計どおり動作し侵害されておらず、顧客の侵害されたアプリケーションから取得された認証情報でAWSアカウントにアクセスしたと説明した。記事はAntiFoxの発行者が実システムでの使用などを禁じている一方、その制限を強制する技術的制御は説明していないとも述べている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [BleepingComputer, “Hackers use AntiFox AI agents in AWS credential-theft attacks”](https://www.bleepingcomputer.com/news/security/hackers-use-antifox-ai-agents-in-aws-credential-theft-attacks/)。記事本文に表示された公開日: 2026-11-11。

## 変更履歴

- 2026-12-07: 初回登録
