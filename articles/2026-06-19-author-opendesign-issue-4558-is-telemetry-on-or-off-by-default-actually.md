---
name: "OpenDesign Issue #4558: Is telemetry on or off by default actually?"
genre: "article"
url: "https://github.com/nexu-io/open-design/issues/4558"
published: "2026-06-19"
flags: ["unverified"]
risk_notes: "Issueは2026-06-19時点の問題と議論を記録したもの。現在の公式プライバシー文書は任意の分析・会話内容共有は既定で有効とし、設定で無効化できる一方、安全・信頼性テレメトリーは別扱いと説明している。Issueで挙がった既定値や修正議論を現行全バージョンの挙動とみなさないこと。X投稿にある他の疑惑はこのIssueでは裏付けられない。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/xueyu1125/status/2129949358762373293"]
fetched_at: "2027-01-02T11:38:08.413819+00:00"
---

# OpenDesign Issue #4558: Is telemetry on or off by default actually?

## テーマ

- OpenDesignの利用状況テレメトリー既定値について、コードコメントと当時のプライバシー文書に食い違いがあると報告したIssue。

## 著者の主張

- Issue投稿者は、初回起動時にテレメトリーが有効な状態で動くコードコメントと、「利用者が選択するまで送信しない」とするPRIVACY.mdの説明が矛盾すると指摘。後続のメンテナーコメントでは、当時の既定設定で会話内容も有効になり得る点を問題として挙げ、会話内容の既定値変更を提案した。

## 裏取り・注意点

- Issue本文には、コードコメントと文書の矛盾、および修正提案の経緯が記録されている。現在の同リポジトリのPRIVACY.mdは、製品分析と品質トレースは既定で有効で設定から無効化できる一方、安全・信頼性テレメトリーは別系統で一般の分析トグルでは無効化されないと説明する。これは公式文書上の説明であり、この確認では特定バージョンを実行して独立検証していない。X投稿にある自部署版ログイン、課金、模倣等の主張は本Issueの範囲外。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 対象記事: https://github.com/nexu-io/open-design/issues/4558
現行の公式プライバシー説明: https://github.com/nexu-io/open-design/blob/main/PRIVACY.md

## 変更履歴

- 2027-01-02: 初回登録
