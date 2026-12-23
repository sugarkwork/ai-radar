---
name: "Claude 3D Buildsでアイデアを立体物にする"
genre: "article"
url: "https://x.com/claudeai/status/2135497794446372898"
published: "2026-12-21"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/masahirochaen/status/2135549395680784734"]
fetched_at: "2026-12-23T02:18:08.033266+00:00"
---

# Claude 3D Buildsでアイデアを立体物にする

## テーマ

- Claudeの3D Buildsを使い、チャットで物体を設計・調整し、シミュレーションやストレステストを経て、3Dプリントまたは他の方法で製作する流れ。

## 著者の主張

- Anthropicの公式記事では、作りたい物の説明、写真、スケッチ、CADファイルから設計を始められ、チャットやモデル上のコメントで修正したり、寸法を調整したりできると説明している。利用手順は、チャットでClaudeに3D Buildsを使うよう頼んで作りたい物を説明するか、Artifactsメニューから3D Buildsを開く。Build it画面で必要部品や製作手順を確認できる。公式ヘルプでは、造形を変更する操作、部品寸法の入力、距離の測定、断面・分解表示、旧版への復元、スライサー用3MFの保存手順も案内されている。STL・3MF・STEPへの書き出しに対応するとしている。

## 裏取り・注意点

- Anthropicの公式記事とヘルプで、開始方法、対応プラン、出力形式、使用量、シミュレーションの注意点を確認。公式ヘルプによると、3D Buildsはベータ版でPro・Max・Ultraプランが対象。利用量は通常のチャットより多く、設定でCloud code execution and file creation（新しい設定画面ではCreate and edit files）を有効にする必要がある。ストレステストは推定で、部品を一つずつ調べ、接合部・転倒・急な衝撃を考慮せず、造形物のインフィルも十分に考慮しない場合がある。安全に関わる物は専門家の確認が必要。ここに記した機能と手順は提供元の説明に基づくもので、実機での検証や独立した性能評価を示すものではない。

対応言語: Claudeとのチャットは英語以外の言語にも対応すると公式ヘルプが説明。ボタンとメニューは英語。対応言語の網羅的な一覧は確認できない。（出典: https://support.claude.com/en/articles/19151300-get-started-with-claude-3d-builds）
日本語対応: 日本語を含む個別言語の明示は確認できず。公式ヘルプは英語以外の言語でチャット可能と説明しているが、日本語対応を個別には特定していない。（出典: https://support.claude.com/en/articles/19151300-get-started-with-claude-3d-builds）

## 出典

- Anthropic公式記事「Turn ideas into physical objects with Claude 3D Builds」およびClaude Help Center「Get started with Claude 3D Builds」。

## 変更履歴

- 2026-12-23: 初回登録
