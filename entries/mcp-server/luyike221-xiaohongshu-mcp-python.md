---
name: "AI 社交媒体运营全栈解决方案"
genre: "mcp-server"
url: "https://github.com/luyike221/xiaohongshu-mcp-python"
flags: ["unverified"]
risk_notes: "unverified。実用性・再現性・収益性は未確認。READMEのMIT表記に対しGitHubのライセンス判定はunknown。利用許諾は要確認。 GitHub APIでライセンスを確認できていません。"
repo: "luyike221/xiaohongshu-mcp-python"
stars: 154
forks: 34
open_issues: 2
size_kb: 52069
language: "TypeScript"
created: "2025-10-23"
updated: "2026-05-13"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/kanta13jp1/status/2134125427585409165"]
fetched_at: "2026-12-22T14:46:33.198138+00:00"
---

# AI 社交媒体运营全栈解决方案

## 出来ること

- READMEによると、小紅書向けの文案生成、画像・動画生成、ブラウザー操作、データ収集をMCPサービスとして構成し、AIスケジューラーから利用できる。投稿や戦略最適化の機能は作者の説明であり、動作は未確認。

## 目的・背景

- 小紅書のコンテンツ制作と運用を、独立したサービスとAIによるタスク調整に分ける構成。

## 依存関係

- READMEはuv、FastMCP、Playwrightを挙げる。画像生成には通義万相のAPIキー、動画設定例にはLLMとPexels/PixabayのAPIキーがある。

## 実行条件

- READMEの要件はPython 3.11以上、uv、Linux/macOS/Windows。ブラウザー操作用にChromiumをインストールする。GPU加速を使う場合はNVIDIA GPUとNVENC対応が必要。外部サービスの料金やアカウント条件は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに従いリポジトリを取得し、対象サービスのディレクトリで `uv sync` を実行する。画像生成なら `.env` に `WANT2I_API_KEY` と `WANT2I_BASE_URL` を設定し、`uv run python -m image_video_mcp.main` で起動する。スケジューラーは `config/config.example.yaml` を `config/config.yaml` にコピーして設定後、`uv run python run.py` で起動する。

## 変更履歴

- 2026-12-22: 初回登録
