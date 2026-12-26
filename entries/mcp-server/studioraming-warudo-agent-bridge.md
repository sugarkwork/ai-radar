---
name: "WARUDO Agent Bridge"
genre: "mcp-server"
url: "https://github.com/StudioRaming/warudo-agent-bridge"
repo: "StudioRaming/warudo-agent-bridge"
license: "MIT"
stars: 10
language: "C#"
created: "2026-09-28"
updated: "2026-12-18"
forks: 0
open_issues: 0
commits_30d: 17
commit_cadence: "weekly"
commits_90d: 100
size_kb: 1865
archived: false
flags: ["unverified"]
risk_notes: "READMEの概要には86 tools、本文には91 toolsと異なる記載があります。掲載されている実行例は作者による報告で、独立した動作確認ではありません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2132868298845163965"]
fetched_at: "2026-12-26T08:37:37.264098+00:00"
---

# WARUDO Agent Bridge

## 出来ること

- チャットでの指示をMCPツールに変換し、WARUDO内のカメラ移動、表情変更、ポーズ設定、撮影、シーン情報の取得などを行うブリッジです。READMEには、キャラクターの表情一覧を取得してからblendshapeを選ぶ例、身体部位のポーズ指定、カメラ撮影、スケルトン表示によるポーズ確認などが掲載されています。README本文では91個のツールと説明されていますが、概要にある投稿由来の説明では86個となっており、個数は資料内で一致しません。実行例はREADMEで作者が掲載したものです。

## 目的・背景

- 通常のチャットだけではPC上のWARUDOを操作できないため、MCPツールを介してAIアプリからWARUDOを操作する構成です。READMEによると、ブリッジはPC上のファイル経由でWARUDOと通信し、インターネットポートは開きません。チャット内容やAIが読み取るシーン情報・撮影画像は、通常のチャットと同様に各AIサービスのサーバーで扱われます。

## 依存関係

- READMEに記載された要件は、Windows上で動作するWARUDOと、同じPC上で動作する対応AIアプリです。READMEはClaude Desktop、Claude Code、Codex、ChatGPT Desktopへの接続案内を掲載しています。

## 実行条件

- READMEの説明ではWindowsのみ対応です。WARUDOとAIアプリを同じPCで起動します。AIアプリ側の利用料金は各サービスの料金体系に従います。

対応言語: AIへの操作指示の自然言語対応範囲はREADMEで明記されていません。README自体には英語、韓国語、日本語版へのリンクがありますが、これはREADMEの翻訳であり、操作指示の対応言語を示す根拠ではありません。（出典: https://github.com/StudioRaming/warudo-agent-bridge）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従ってインストールコマンドを貼り付け、利用するAIアプリ（Claude Desktop、Claude Code、Codex、ChatGPT Desktop）の接続設定を行います。接続後、チャットで「正面から全身を撮影」「笑顔にして」などと指示します。READMEには詳細な段階別インストール手順とトラブルシューティングもあります。

## 変更履歴

- 2026-12-26: 初回登録
