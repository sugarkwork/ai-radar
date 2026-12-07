---
name: "rust-blender-mcp"
genre: "mcp-server"
url: "https://github.com/EL4CTEO/rust-blender-mcp"
repo: "EL4CTEO/rust-blender-mcp"
license: "Apache-2.0"
stars: 360
language: "Rust"
created: "2026-12-03"
updated: "2026-12-05"
forks: 19
open_issues: 0
commits_30d: 15
commit_cadence: "weekly"
commits_90d: 15
size_kb: 5202
archived: false
flags: ["unverified"]
risk_notes: "投稿者が述べる「3Dモデルを20パーツに分割し、リギングして槍を握らせる」効果は、添付READMEでは確認できない。READMEの速度比較は同README記載の特定環境での測定。"
type: "repo"
added: "2026-12-07"
first_seen: "2026-12-07"
sources: ["https://x.com/0xKense1/status/2129585502839812117"]
fetched_at: "2026-12-07T09:35:16.848523+00:00"
---

# rust-blender-mcp

## 出来ること

- 公式READMEによると、モデリング、マテリアル、UV、ベイク、アニメーション、レンダリング、エクスポートなどの26種の型付きツールを提供する。シーン変更をトランザクションとして扱い、応答に差分を含め、失敗時にロールバックすると説明している。シーンやビューポート等の画像取得にも対応する。これらはREADMEに記載された機能説明で、個別の制作成果を独立に確認したものではない。

## 目的・背景

- BlenderをMCP経由で操作するRust製サーバー。READMEは、モデルにPythonを書かせる頻度を抑えること、変更を一段階でUndoできることを特徴として挙げる。

## 依存関係

- README記載の導入方法はnpmまたはCargo。Blender拡張を追加し、Claude MCPクライアントまたはMCPサーバー設定に対応する別クライアントから接続する。

## 実行条件

- README記載の対応OSはWindows、Linux、macOS。Blender 4.2以降が必要。Python実行ポリシーは既定でguardedで、`--exec off`で無効化できる。`--read-only`はシーン変更とファイル書き込みを拒否する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順: `npm install -g @el4cteo/rust-blender-mcp`（または `cargo install rust-blender-mcp`）、続いて `rust-blender-mcp install` を実行してBlender拡張を追加し、`claude mcp add --scope user blender -- rust-blender-mcp` でClaudeに登録する。Blenderを開いて利用する。`rust-blender-mcp doctor`で接続経路を診断できる。

## 変更履歴

- 2026-12-07: 初回登録
