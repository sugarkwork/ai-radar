---
name: "Scaling a coordinated response to critical vulnerabilities"
genre: "article"
url: "https://openai.com/index/vulnerability-response-with-ai/"
published: "2026-12-08"
flags: ["unverified"]
risk_notes: "影響範囲の調査、ラボでの検証、一時的な防御策の設計・試験はOpenAIによる報告であり、この記事だけでは手順や結果を独立に再現・確認できない。記事はMicrosoftの更新情報にも触れているが、対象バージョンや適用条件はMicrosoftの案内で確認する必要がある。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/tetumemo/status/2130981104689766679"]
fetched_at: "2026-12-28T01:48:09.874534+00:00"
---

# Scaling a coordinated response to critical vulnerabilities

## テーマ

- NemesIIS脆弱性の影響がMicrosoft Exchange ServerとSharePoint Serverで異なる可能性を調査し、修正前の防御策も検討したというOpenAIの対応事例。

## 著者の主張

- OpenAIの記事によると、Searchlight CyberのAdam KuesがCodexとOpenAIのDaybreakモデルを使ってWindows上の.NETに関する脆弱性を発見した。OpenAIはCodexでExchangeとSharePointのバイナリを調べ、自社が所有するシステムを使った管理環境で結果を検証したと述べている。記事では、試験したExchangeサーバーでは未認証でコード実行が可能で、試験したSharePointサーバーではサイト内容の追加・編集権限を持つアカウントが必要だったと説明する。Searchlight CyberとMicrosoftへ共同報告し、CISAにも通知したほか、Microsoftの修正作成中に一時的な防御策を設計・試験したとしている。

## 裏取り・注意点

- 上記の調査内容、試験結果、報告・連携の経緯は記事中のOpenAIによる説明。記事は具体的な再現手順、影響する全バージョン、暫定防御の設定値を示していないため、実用性や再現性は未確認。OpenAI自身もMicrosoftの更新情報がExchangeとSharePoint以外にも影響範囲を示しているとして、Windows環境にある影響対象の.NET Frameworkを確認し、該当する更新とMicrosoftの案内を確認するよう促している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [OpenAI: Scaling a coordinated response to critical vulnerabilities](https://openai.com/index/vulnerability-response-with-ai/)

## 変更履歴

- 2026-12-28: 初回登録
