---
name: "Google Cloud Gemini platform in express mode 概览"
genre: "article"
url: "https://docs.cloud.google.cn/gemini/platform/models/start/express-mode"
published: "2026-12-25"
flags: ["unverified"]
risk_notes: "公式ページは対象を「対象となる新規Google Cloudユーザー」とし、@gmail.comアカウントや指定クォータ等の条件を示しています。投稿の「個人Gmailで申請可能、カード不要」という要約だけでは全ての適格条件・制限は分かりません。90日後にCloud Billingを有効化しない場合はExpress Modeへのアクセスが停止すると公式ページに記載されています。記事の手順は公式資料に基づきますが、個別アカウントでの利用可否や実動作は未確認です。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/lwssfxhj/status/2136561990076379341"]
fetched_at: "2026-12-26T03:07:52.988487+00:00"
---

# Google Cloud Gemini platform in express mode 概览

## テーマ

- Google Cloud Gemini platformのExpress Modeについて、利用開始条件、利用可能な機能・モデル、APIキー認証、90日間の期間と通常モードとの差を説明する公式ドキュメント。

## 著者の主張

- Googleは、対象となる新規Google Cloud利用者が@gmail.comアカウントで登録すると、指定クォータ内で最大90日間、Geminiを無料で試せ、請求情報を登録せずに開始できると説明しています。Express ModeではAPIキーが提供され、対応APIを利用できます。記事にはStudioからコードを取得し、APIキーでリクエストを認証する手順、利用可能モデルとレート制限が掲載されています。

## 裏取り・注意点

- 確認した一次資料はGoogle Cloud公式ドキュメントです。Express Modeはプレビュー機能で、Pre-GA Offerings Termsの対象と記載されています。無料期間は恒常的な無料枠ではなく最大90日間で、クォータ制限があります。対象モデルはページ掲載のモデルに限られ、たとえばGemini 2.5 Pro、2.5 Flash系は毎分10リクエスト、複数のプレビュー系モデルはレート制限がDynamicとされています。90日以内にCloud Billingを有効化しない場合、標準Google CloudアカウントへアップグレードするまでExpress Modeの機能・APIにアクセスできなくなります。

対応言語: 自然言語の入出力対応言語はこのExpress Mode概要ページでは明記されていません。対応言語は利用モデルや設定に依存する可能性がありますが、この資料からは確定できません。（出典: https://docs.cloud.google.cn/gemini/platform/models/start/express-mode）
日本語対応: 不明。この公式概要ページにはGeminiの日本語入出力対応について明記がありません。（出典: https://docs.cloud.google.cn/gemini/platform/models/start/express-mode）

## 出典

- Google Cloud公式「The Gemini platform in express mode overview」: https://docs.cloud.google.cn/gemini/platform/models/start/express-mode

## 変更履歴

- 2026-12-26: 初回登録
