---
name: "Google Built a Giant ‘Mirror Dimension’ Internet to Test Its Chrome AI Agents"
genre: "article"
url: "https://www.wired.com/story/google-built-a-giant-mirror-dimension-internet-to-test-its-chrome-ai-agents/"
published: "2026-11-19"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2123763304552091955"]
fetched_at: "2026-12-25T22:49:40.422261+00:00"
---

# Google Built a Giant ‘Mirror Dimension’ Internet to Test Its Chrome AI Agents

## テーマ

- Google Chromeのブラウザーエージェント「auto browse」を、実サイトにアクセスさせずに評価するための合成Web環境「Mirror Dimension」を紹介する記事。

## 著者の主張

- WIREDは、買い物サイトやSNS、銀行ダッシュボードを模した隔離環境で、エージェントに実際のブラウジングに近い操作や隠れたプロンプトインジェクションへの耐性テストをさせると説明している。また、サイト生成エージェントなどを使い、環境を広く作り込んだとしている。

## 裏取り・注意点

- Google Chrome AI Securityの一次資料は、隔離サンドボックス、ローカルの通信プロキシ、合成サイト、サンドボックス内に事前設定した独自ルート証明書を使う構成を説明している。Googleは、実URLへのアクセスを装いながら通信を合成サイトへルーティングし、試行ごとに初期状態へ戻す設計だと述べている。これはGoogleによる設計説明であり、記事や一次資料だけからエージェントの安全性や実サイトでの有効性が独立検証済みとは判断できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- WIRED記事と、Google Chrome AI Securityチームの技術記事「Mirror Dimension for Agents: Evaluating Browser-Use Agents Without the Web」。

## 変更履歴

- 2026-12-25: 初回登録
