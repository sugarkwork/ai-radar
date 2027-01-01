---
name: "OpenAI Disables Codex Analytics Feature After Git Diff Uploads"
genre: "article"
url: "https://www.unite.ai/openai-disables-codex-analytics-feature-after-git-diff-uploads/"
published: "2026-12-31"
flags: ["unverified"]
risk_notes: "記事がまとめる調査では、ChatGPT Desktop 26.1218.102019を限定されたテスト環境で調べ、通信の送信とHTTP 200での受理を確認したとしている。サーバー側の保存、内部アクセス、学習への利用は通信観測では確認できない。OpenAI側の説明として、受信データは利用されなかったと記事は報告している。現行版や全アカウントでの挙動はこの記事のテストからは確認できない。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/RealMarvelX/status/2138730385475272981"]
fetched_at: "2027-01-01T14:46:01.422924+00:00"
---

# OpenAI Disables Codex Analytics Feature After Git Diff Uploads

## テーマ

- ChatGPT DesktopのCodex関連分析イベントが、分析設定とアカウントの学習設定を無効にした条件でも、ローカルGit差分を送信したとする調査とOpenAIの対応を扱う。

## 著者の主張

- Unite.AIは、Moothの調査として、特定のmacOS版デスクトップアプリで合成ファイルを使ったテスト中、短い入力の後に未コミット変更などを含むイベントが送信され、HTTP 200で受理されたと報告する。記事は、別のLinux ARM64テスト報告にも触れ、OpenAIが機能を無効化し、サーバー側で破棄する変更を行ったと伝えている。これらは記事および調査者・OpenAI側の報告であり、独立した本項目の実機検証結果ではない。

## 裏取り・注意点

- 記事中の調査条件はChatGPT Desktop 26.1218.102019など特定のビルドとテスト環境に限られる。ネットワーク観測で示されるのは送信と受理までで、サーバー側の保存や後続利用を証明しない。OpenAIの説明では受信データは利用されなかったとされる。現行版や対象アカウント全般の挙動はこの記事から確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Unite.AI記事（2026-12-31公開）。技術調査として記事が紹介するMoothの一次資料: https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass

## 変更履歴

- 2027-01-01: 初回登録
