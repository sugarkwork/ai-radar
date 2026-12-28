---
name: "LumReels"
genre: "video-gen"
url: "https://github.com/lumtekvn/lumreels"
repo: "lumtekvn/lumreels"
license: "MIT"
stars: 1044
language: "JavaScript"
created: "2026-11-27"
updated: "2026-12-28"
forks: 312
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 19546
archived: false
flags: ["unverified"]
risk_notes: "確認できたREADME本文が途中で切れているため、記載範囲外の機能や条件は未確認。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/TheArthiAI/status/2130569845574177040"]
fetched_at: "2026-12-28T18:29:11.563582+00:00"
---

# LumReels

## 出来ること

- 文章とスタイルを指定すると、AIが新しいHTML/SVG/WebGLシーンをコード生成し、プレビューを確認してMP4にレンダリングする。縦型9:16を既定とし、16:9、4:3、3:4にも対応するとREADMEに記載。音楽、効果音、英語またはベトナム語のナレーションを含められる。160以上のスタイル、CLI・REST API・MCPサーバーも説明されている。これらはREADMEの説明であり、独立した動作確認はしていない。

## 目的・背景

- ストック映像やドラッグ＆ドロップ式テンプレートを使わず、文章ごとに新しいアニメーションシーンをコード生成して動画化するプロジェクト。

## 依存関係

- READMEではNode.js 22以上を掲示。編集機能の初回セットアップにはPython 3.10–3.12と約6 GBが必要と記載。音声生成は英語にKokoro、ベトナム語にVieNeuをローカル利用し、edge-ttsをオンラインのフォールバックとして説明。全機能に共通する依存関係の一覧は確認できていない。

## 実行条件

- README記載の導入方法はmacOS/Linuxでインストールスクリプトを実行して`lumreels`を起動、WindowsではSetup ZIPを展開して`LumReels-Setup.cmd`をダブルクリック。利用にはAnthropic APIキー、Claude Code、またはローカルモデルを使えると説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- macOS/LinuxではREADME記載のinstallスクリプトを実行し、`lumreels`を起動する。WindowsではREADME記載のSetup ZIPを展開して`LumReels-Setup.cmd`を実行する。その後、AnthropicキーまたはClaude Code／ローカルモデルを選んで文章から動画を作る。キーや外部サービスの詳細条件はこの確認範囲では未確認。

## 変更履歴

- 2026-12-28: 初回登録
