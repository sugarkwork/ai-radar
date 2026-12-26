---
name: "DeepSeek Computer Use セットアップガイド"
genre: "article"
url: "https://api-docs.deepseek.com/guides/computer_use/"
published: "2026-12-14"
flags: []
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/rS_alonewolf/status/2132464041641877832"]
fetched_at: "2026-12-26T16:37:05.557008+00:00"
---

# DeepSeek Computer Use セットアップガイド

## テーマ

- DeepSeekモデルをデスクトップアプリで使うComputer Useの対応条件と設定方法。

## 著者の主張

- DeepSeek公式ガイドは、画面上の情報に基づきモデルがクリック・入力・スクロールを判断し、クライアントが操作を実行して結果をモデルへ返す仕組みと説明している。V4.1-Flash-1214以降が対応し、DeepSeek Harness、Codexなどで利用できるとしている。

## 裏取り・注意点

- 公式ガイドに記載された手順: DeepSeek Harnessではプラグイン設定でComputer Useを有効にし、macOSではアクセシビリティと画面収録の権限を許可する。CodexではDeepSeek接続設定を行い、モデル deepseek-flash を選択して @computer を使う。Claude CodeやCursor等ではDSHのMCPサーバーを設定でき、既定の同意設定は elicit とされる。対応OSはmacOS 14以降とWindows 11 x64で、WSLは非対応。一部システムアプリは未対応で、Windowsではロック画面やUACが操作を妨げる場合がある。これはガイド記載内容の要約であり、実機での再現性は未確認。自動化の許可前に対象アプリの規約を確認するよう同ガイドは案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [DeepSeek API Docs: Computer Use](https://api-docs.deepseek.com/guides/computer_use/) — 対応モデル、設定手順、利用上の制限を記載。

## 変更履歴

- 2026-12-26: 初回登録
