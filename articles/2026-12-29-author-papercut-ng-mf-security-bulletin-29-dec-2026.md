---
name: "PaperCut NG/MF Security Bulletin (29 Dec 2026)"
genre: "article"
url: "https://www.papercut.com/kb/Main/papercut-ng-mf-security-bulletin-29-dec-2026/"
published: "2026-12-29"
flags: ["unverified"]
risk_notes: "公式速報の記載内容を整理したもので、個別環境での侵害有無や修正適用後の動作は確認していない。速報は更新される可能性がある。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2138488519060570609"]
fetched_at: "2026-12-31T05:56:53.628202+00:00"
---

# PaperCut NG/MF Security Bulletin (29 Dec 2026)

## テーマ

- PaperCut NG/MFの複数のセキュリティ問題に関する公式速報。影響版と更新先、アップグレード手順、更新までの緩和策、侵害兆候の確認項目をまとめている。

## 著者の主張

- PaperCutは、インターネットに公開されたサーバーへの標的型攻撃を把握し、複数の脆弱性を組み合わせることでApplication Server上でコード実行に至り得ると説明している。公式速報は26.xでは26.0.7以前、25.xでは25.0.14以前をそれぞれ26.0.8、25.0.15へ更新し、24.x以前は26.0.8へ移行するよう案内。更新手順として、バックアップとアップグレードチェックリストの確認、Application Server・Site Server・セカンダリ印刷サーバーの同一リリース系列への更新、新版番号の確認を挙げる。すぐに更新できない場合はインターネットからの受信アクセスを遮断し、信頼できるユーザー・機器に内部アクセスを制限するよう推奨。見覚えのないアカウント、設定変更、予期しないプラグイン、ログの欠落や変更などを侵害兆候として確認するよう記載している。

## 裏取り・注意点

- 内容はPaperCut自身の速報に基づく。影響版・更新先・手順は同速報の記載であり、独立した実機検証ではない。速報には全OS（Windows、Linux、macOS）のPaperCut NG/MFが影響対象とある。PaperCut Hive、Pocket、Mobility Print、Print Deployは対象外と記載。掲載内容は個別環境での影響や侵害を判定するものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- PaperCut公式『PaperCut NG/MF Security Bulletin (29 Dec 2026)』。ページ上の最終更新表示は2026年12月31日。

## 変更履歴

- 2026-12-31: 初回登録
