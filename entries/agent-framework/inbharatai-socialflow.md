---
name: "SocialFlow"
genre: "agent-framework"
url: "https://github.com/inbharatai/SocialFlow"
repo: "inbharatai/SocialFlow"
license: "unknown"
stars: 60
language: "Python"
created: "2026-03-14"
updated: "2026-05-09"
forks: 18
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 76
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は「6つのGrok Bot」と紹介していますが、READMEは6エージェント構成を説明し、AIプロバイダーとしてOllama、OpenAI、Anthropic、Google Geminiを挙げています。README上でGrokの利用は確認できません。 READMEの機能・安全性・料金に関する記述は開発者の説明であり、独立した実機検証ではありません。投稿の「Grok Bot」表現はREADMEに確認できず、READMEではOllama、OpenAI、Anthropic、Google GeminiがAIプロバイダーとして挙げられています。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Karloeb0/status/2131234267078550009"]
fetched_at: "2026-12-27T21:35:46.757056+00:00"
---

# SocialFlow

## 出来ること

- READMEによると、ニュース収集、投稿計画、文章・画像の生成、レビュー、予約・投稿、分析を6つのエージェントで分担します。LinkedIn、X、Facebook、Instagram、Discord、Reddit、Medium、Substack、HeyGen、beehiiv、MailerLite、Brevoを対応先として記載しています。

## 目的・背景

- READMEは、ニュース発見からコンテンツ作成、スケジュール、複数プラットフォームへの投稿までを自動化する、セルフホスト型のAIソーシャルメディア管理ツールとして紹介しています。

## 依存関係

- README記載の技術スタックはPython 3、FastAPI、SQLite、APScheduler、Playwright（Chromium）、React、Pillow、FFmpegです。AIプロバイダーとしてOllama、OpenAI、Anthropic、Google Geminiを挙げています。

## 実行条件

- READMEのQuick Startでは、backendディレクトリでPython仮想環境を作成し、requirements.txtから依存関係を入れ、PlaywrightのChromiumをインストールしてmain.pyを起動します。プロバイダーや認証情報など、各機能の詳細な実行条件はREADMEの設定項目を確認してください。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: `cd backend` → `python3 -m venv .venv` → 仮想環境を有効化 → `pip install -r requirements.txt` → `playwright install chromium` → `python main.py`。

## 変更履歴

- 2026-12-27: 初回登録
