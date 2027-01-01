---
name: "Zapier discloses internal Looker breach involving customer records and possible credential exposure"
genre: "article"
url: "https://forethreat.com/news/zapier-looker-analytics-breach-customer-data-credentials-dec-2026/"
published: "2026-12-31"
flags: ["unverified"]
risk_notes: "影響を受けた顧客数と、個々の認証情報が保持・使用されたかは未確定。記事は更新される可能性がある。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2138954915066347961"]
fetched_at: "2027-01-01T17:42:29.124733+00:00"
---

# Zapier discloses internal Looker breach involving customer records and possible credential exposure

## テーマ

- Zapierの内部分析ツールLookerへの不正アクセスと、顧客データおよびZap設定情報への影響に関する解説記事。

## 著者の主張

- ForeThreatは、Zap設定に直接入力されたAPIキー、トークン、パスワードなどは露出したものとして扱い、発行元で失効・交換するよう案内している。また、ZapierのApp Connectionsに保存された認証情報は、同社が現時点で影響の証拠を確認していないものとして区別している。

## 裏取り・注意点

- Zapierの公式告知は、2026年3月30日から7月27日にかけて、従業員アカウントを使った第三者がLooker経由で顧客記録とZap設定データを照会したと説明している。顧客名、メールアドレス、ハッシュ化されたパスワード、サポートチケットの一部が含まれ、Zap設定に直接入力した認証情報も露出した可能性がある。個別の認証情報が保持・使用されたか、影響顧客数は確定していない。Zapierは標準のApp Connectionsに保存された認証情報やZap実行データについて、現時点でアクセスの証拠はないとしている。記事にある確認・交換手順は記事の解説であり、個別環境での実施結果を示すものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- ForeThreatの記事および記事内で参照されているZapierの公式セキュリティ告知。

## 変更履歴

- 2027-01-01: 初回登録
