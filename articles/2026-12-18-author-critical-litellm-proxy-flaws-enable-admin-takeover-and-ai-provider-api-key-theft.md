---
name: "Critical LiteLLM Proxy Flaws Enable Admin Takeover and AI Provider API Key Theft"
genre: "article"
url: "https://thehackernews.com/2026/12/critical-litellm-proxy-flaws-enable.html"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "実機での再現性・運用環境での有効性は未確認。記事は脆弱性情報をLiteLLMのアドバイザリに基づいて報じ、実証手順の一部はVero Securityのテスト環境での報告として紹介している。記事によれば、既に侵害された環境でアップグレードが攻撃者の作成した管理者アカウント等を無効化するかは明らかでない。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/yatish_me/status/2135125037049168328"]
fetched_at: "2026-12-22T01:28:52.339597+00:00"
---

# Critical LiteLLM Proxy Flaws Enable Admin Takeover and AI Provider API Key Theft

## テーマ

- LiteLLM Proxyの複数の脆弱性と、修正・暫定対応および侵害調査の手がかり。

## 著者の主張

- 記事は、認証処理とルートハンドラーがリクエスト本文を異なる方法で二度解析し、form形式のContent-Typeが大文字小文字混在の場合に認証側が空本文として扱う問題などを説明する。著者によれば、任意の有効な仮想キーを持つ利用者が上流接続先を指定してプロバイダーAPIキーを取得したり、プロキシの環境変数を読んだりできる可能性がある。記事は別の権限昇格、支出記録改ざん、OAuth MCPのエンドポイント検証に関する問題も紹介する。影響と条件は脆弱性ごとに異なる。

## 裏取り・注意点

- 記事はLiteLLMのアドバイザリに基づく修正バージョンとして1.108.33、1.112.9、1.113.7、1.114.1を挙げる。暫定策として、前段のリバースプロキシまたはロードバランサーでContent-Typeのメディアタイプが小文字でない要求を拒否する方法、disable_spend_logsとdisable_error_logsをtrueにしてcustom_code guardrailを避ける方法、OAuth MCPサーバーのエンドポイントを明示して信頼できないサーバーを除く方法を記載。Vero Securityの報告として、混在ケースのContent-Typeを使ったテスト環境でのキー取得と環境変数読み取り、エッジログやspendログの確認および疑いがある場合の秘密情報ローテーションも紹介している。これらは記事および引用元の説明であり、ここでは独立した実機検証をしていない。記事は悪用の有無や、アップグレードによる既取得アクセスの解消について不明としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- The Hacker News記事（Swati Khandelwal、2026-12-18）。記事内でLiteLLMのセキュリティアドバイザリとVero Securityの報告を参照。

## 変更履歴

- 2026-12-22: 初回登録
