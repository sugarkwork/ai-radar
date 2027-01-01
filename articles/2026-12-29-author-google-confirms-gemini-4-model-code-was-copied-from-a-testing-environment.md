---
name: "Google confirms Gemini 4 model code was copied from a testing environment"
genre: "article"
url: "https://thehackernews.com/2026/12/google-confirms-hackers-stole-gemini-4.html"
published: "2026-12-29"
flags: ["unverified"]
risk_notes: "Google has not specified the exact data copied or the nature of the credential-related vulnerability, and has not attributed the incident to a threat actor. Claims about no access to user, customer, training data, or other models are Google’s reported findings, not independently verified findings in the sources reviewed."
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2138113343852524012"]
fetched_at: "2027-01-01T22:36:34.819999+00:00"
---

# Google confirms Gemini 4 model code was copied from a testing environment

## テーマ

- Googleが、Geminiモデルを置いていた独立したクラウド試験環境への侵入と、Gemini 4 HydrogenおよびGemini 4 Carbonのコードコピー持ち出しを公表した件。

## 著者の主張

- The Hacker Newsは、従業員の認証情報に関わる弱点が悪用され、2026年12月24日と25日に試験環境へ侵入されたと報じている。Googleは攻撃者のアクセスを遮断し、顧客・利用者・学習データへの不正アクセス、モデル改ざん、内部関係者の関与、他モデルへのアクセスの兆候はないと説明した。また、AIモデルのコードへのアクセスや持ち出しを狙う試みが複数あるとして、自動検知、anti-distillation sampling、迅速なアカウント対処、Google Secure AI Frameworkの制御を挙げている。これらの影響評価と対策の説明はGoogleによる報告である。

## 裏取り・注意点

- Googleの公式告知とAlphabetのSEC Form 8-Kは、侵入日、従業員の認証情報に関わる脆弱性、2モデルのコードコピー、アクセス遮断を同様に説明している。Googleは持ち出された内容の正確な範囲や脆弱性の詳細を公表していない。確認した資料の範囲では、第三者による独立した侵入調査結果は確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [The Hacker News記事](https://thehackernews.com/2026/12/google-confirms-hackers-stole-gemini-4.html)（2026-12-29公開）。[Google公式告知](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/)。[AlphabetのSEC Form 8-K](https://www.sec.gov/Archives/edgar/data/1652044/000165204426000091/goog-20261224.htm)。

## 変更履歴

- 2027-01-01: 初回登録
