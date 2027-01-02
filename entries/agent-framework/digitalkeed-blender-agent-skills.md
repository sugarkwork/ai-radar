---
name: "Blender Agent Skills"
genre: "agent-framework"
url: "https://github.com/digitalkeed/blender-agent-skills"
repo: "digitalkeed/blender-agent-skills"
license: "unknown"
stars: 123
language: "Python"
created: "2026-12-08"
updated: "2026-12-15"
forks: 8
open_issues: 1
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 8813
archived: false
flags: ["unverified"]
risk_notes: "Claude Codeはインストーラーの配置確認のみで、スキル検出とシーン制作ワークフローは未検証。記載された独立テストは開発時の単一試行で、統制された比較評価ではない。ライセンスはGitHub API上でunknown。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/BeyondTheBoxCN/status/2137783169596477715"]
fetched_at: "2027-01-02T05:53:31.119506+00:00"
---

# Blender Agent Skills

## 出来ること

- Blenderを使うエージェント向けに、アートディレクション、モデリング、マテリアル、照明、構図、レンダリング、レビュー、書き出しを扱う8つのスキルを提供する。READMEにはCodex向けの導入例、既存シーンの照明改善やレンダーのレビュー依頼例、ローカルでBlenderのサンプルを生成する手順がある。

## 目的・背景

- ブロックアウトから最終レンダーまでの3D制作工程を、エージェントが反復して進められるよう案内するスキル集。READMEは、スクリプトの成功と画像の仕上がりを区別し、プレビューの確認と根拠に基づくレビューを含むワークフローを説明している。

## 依存関係

- README記載では、ローカルスキルを読み取り、スクリプト実行と画像確認ができるコーディングエージェント、ローカルにインストールされたBlender、インストーラー用のPython 3.9以上が必要。インストーラーはPython標準ライブラリのみを使用する。MCPコネクターは任意で、エージェントがローカルBlenderを実行できる場合は不要。

## 実行条件

- READMEではCodexでフルシーンのワークフローをテスト済み。Claude Codeはインストーラーのプロジェクト配置を確認済みだが、スキル検出とフルシーン制作は未テスト。ローカルレンダーチェック環境はBlender 5.2.3 LTS、Cycles CPU、AgX。サンプル実行にはBlender実行ファイルがパス上にあることが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得し、Codexでは `python3 install.py --agent codex --scope user` を実行する。プロジェクト単位で導入する場合は `python3 install.py --agent codex --scope project --project-root /path/to/your-project` を使う。導入内容を先に確認する場合は `--dry-run` を追加する。

## 変更履歴

- 2027-01-02: 初回登録
