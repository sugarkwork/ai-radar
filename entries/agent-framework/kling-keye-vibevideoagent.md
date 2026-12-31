---
name: "VibeVideoAgent"
genre: "agent-framework"
url: "https://github.com/Kling-Keye/VibeVideoAgent"
repo: "Kling-Keye/VibeVideoAgent"
license: "MIT"
stars: 44
language: "Python"
created: "2026-11-26"
updated: "2026-11-26"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 6
size_kb: 149
archived: false
flags: ["unverified"]
risk_notes: "README記載のベンチマーク結果はリポジトリ作者の報告であり、独立検証は確認していない。README抜粋がPreToolUse profileの説明途中で終わっているため、同機能の残りの挙動は不明。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/cutetoxicguy/status/2126051617736966454"]
fetched_at: "2026-12-31T14:24:01.508081+00:00"
---

# VibeVideoAgent

## 出来ること

- 動画制作中のコーディングエージェントに、短いプレビューの視覚・音声確認、問題の指摘、修正後の同じ場面の再確認、完成エンコードの検証を行わせる。Claude CodeとCodexは共通の11個のMCPツールと制作スキルを使い、HTML/Canvas、WebGL/Three.js、React/Remotion、Python（Pillow、Cairo、Manim）、SVG、FFmpeg/TTSのパイプラインを扱うとREADMEに記載されている。README掲載のベンチマークでは、3つのエージェント構成についてL3の各評価軸が向上したと報告されている。

## 目的・背景

- コードが正常終了しても、字幕の重なり、被写体から外れるカメラ移動、ナレーションと映像のずれなど、視聴者に見聞きされる問題は残り得る。READMEでは、マルチモーダル知覚（Gemini）をコーディングコンテキスト外の短期呼び出しで実行し、タイムスタンプと注釈付きのFindingsを返す設計を説明している。各Findingは観測したメディアのSHA-256に結び付けられ、compare_mediaで修正を確認できるとしている。

## 依存関係

- Python 3.11以上、PATH上のFFmpegとffprobe（libx264、AAC、libopusエンコーダーを含む）、Gemini APIキーと動画・音声・構造化出力を受け付けるGeminiモデルが必要。Geminiはsemantic toolsに必要で、planning、probe_media、snapshots、delivery checksはオフラインで動作するとREADMEに記載されている。Claude Code、Codex CLI、またはstdio MCPクライアントと、利用する制作プロジェクトのレンダラーも必要。

## 実行条件

- Linuxを完全サポート対象として記載し、論文で使用した構成としている。macOSもサポートされるが、クライアントがサーバーを途中終了した場合にFFmpeg子プロセスが終了まで残る可能性がある。Windowsは非対応で、WSL2を案内している。導入はリポジトリをcloneし、Python仮想環境を作成して`python -m pip install .`を実行、`vibevideo doctor`で環境を確認する手順。動画プロジェクト内で`vibevideo install claude`または`vibevideo install codex`を実行してクライアント設定を登録する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Python 3.11以上、FFmpeg/ffprobe、クライアントを用意し、README記載の手順でVibeVideoAgentをインストールする。2. 動画プロジェクトにClaudeまたはCodexのMCP設定を登録する。3. クライアント起動環境に`GEMINI_API_KEY`と`VIBEVIDEO_GEMINI_MODEL`を設定してプロジェクトから起動する。4. `vibevideo`スキルに制作 brief を渡す。READMEの例では、要件の引用、リスクの高い箇所のプレビュー確認、問題修正とcompare_mediaによる確認、最終エンコードのprobe・snapshot・納品検証を行う。

## 変更履歴

- 2026-12-31: 初回登録
