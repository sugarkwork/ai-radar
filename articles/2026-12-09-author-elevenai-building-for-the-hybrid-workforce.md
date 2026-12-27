---
name: "ElevenAI: Building for the hybrid workforce"
genre: "article"
url: "https://elevenlabs.io/blog/elevenai"
published: "2026-12-09"
flags: ["unverified"]
risk_notes: "機能説明と性能値はElevenLabsによる説明であり、独立した実機検証ではない。早期アクセスの提供条件や利用可能地域など、記事・確認した資料に記載のない条件は不明。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131637678063903119"]
fetched_at: "2026-12-27T12:49:43.900471+00:00"
---

# ElevenAI: Building for the hybrid workforce

## テーマ

- ElevenAIを、会議メモとアプリ横断の音声入力をまとめ、会議の情報をAIツールへ接続するデスクトップアプリとして紹介する公式発表記事。

## 著者の主張

- 記事によると、会議終了後に文字起こし、要約、アクション項目、フォローアップ草案を作成し、会議中や過去の会議について質問できる。Claude、ChatGPT、Gemini、CodexなどはMCP接続で同じノートを読めるという。文字起こしはScribe v3を使用し、話者ラベルや辞書登録にも対応すると説明している。これらは著者・提供元の説明であり、独立実測結果ではない。

## 裏取り・注意点

- 公式ドキュメントでは、接続手順としてElevenAIのPreferences > Integrations > Connect (MCP)を開き、利用クライアント向けのインストールまたはコマンドを選択する流れを掲載。Claude CodeとCodexのコマンド実行にはNode.jsが必要と記載されている。MCPサーバーはローカルかつread-onlyで、承認して接続したツールだけがノート等を読めるという仕様も確認できる。公式概要は会議アプリとしてZoom、Google Meet、Microsoft Teamsと対面会議を挙げ、音声入力と会議ノートは90以上の言語に対応するとする。公式クイックスタート上のMac要件はApple Silicon、macOS 12以降。記事は早期アクセスと記載するが、確認時点の詳細な提供条件は公式案内を参照すること。

対応言語: 音声入力と会議ノートは90以上の言語に対応すると公式概要が記載。個別言語の完全な一覧や各機能での差異は同ページでは不明。（出典: https://elevenlabs.io/docs/eleven-ai/overview）
日本語対応: 公式ドキュメントの機能説明では音声入力・会議ノートが90以上の言語に対応するとされるが、この記載だけでは日本語を個別に確認できない。日本語の対応可否は不明。（出典: https://elevenlabs.io/docs/eleven-ai/overview）

## 出典

- 発表記事: https://elevenlabs.io/blog/elevenai
公式概要: https://elevenlabs.io/docs/eleven-ai/overview
公式MCP接続手順: https://elevenlabs.io/docs/eleven-ai/connect-your-ai-tools
公式クイックスタート: https://elevenlabs.io/docs/eleven-ai/quickstart

## 変更履歴

- 2026-12-27: 初回登録
