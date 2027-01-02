---
name: "Create 3D Model Skill for Codex"
genre: "coding-agent"
url: "https://github.com/CheshireJCat/create-3d-model-skill"
repo: "CheshireJCat/create-3d-model-skill"
license: "MIT"
stars: 10
language: "Python"
created: "2026-07-29"
updated: "2026-07-31"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 2161
archived: false
flags: ["unverified"]
risk_notes: "READMEは、既定のGLB書き出し契約について新たなBlender受け入れ確認が必要と明記している。READMEに記載された機能・検証状況は独立実測ではない。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2139225174889099752"]
fetched_at: "2027-01-02T08:19:29.217706+00:00"
---

# Create 3D Model Skill for Codex

## 出来ること

- テキスト、参照画像、複数方向図、ワイヤーフレーム、テンプレート、テクスチャ、既存素材を入力に、BlenderMCP経由で3Dモデルを作成・調整するCodex用Agent Skill。既存シーンを先に調査し、ブロックアウトと最終状態の画像を確認しながら、トポロジー、変換、モディファイア、重複を確認する手順を含む。

## 目的・背景

- Blenderを編集可能な制作環境として使い、利用者が指定しない場合はGLBを主成果物、版管理した.blendを編集用ソースとして扱う方針。READMEは、既存オブジェクトを利用者所有として保護し、元シーンの上書きを避けるよう定めている。

## 依存関係

- README記載の要件は、ローカルMCPサーバー対応のCodex、Blender、インストール・接続済みのBlenderMCPアドオン。推奨MCP起動コマンドではuvとPython 3.11を使用し、ahujasid/blender-mcpを指定している。

## 実行条件

- Blenderを開き、3D ViewのサイドバーにあるBlenderMCPタブから接続を開始してから、新しいCodexタスクで$create-3d-modelを呼び出す。READMEの例はBlender 5.2.0 LTS、macOSで検証したと記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. BlenderでBlenderMCP接続を開始する。2. 新しいCodexタスクで$create-3d-modelを明示的に呼び出す。3. 既存シーンを先に調査し、既存オブジェクトを削除しないよう指定する。4. ブロックアウト画像を確認してから形状を調整し、最終画像を確認する。5. GLBを書き出し、版管理した.blendソースを保存する。

## 変更履歴

- 2027-01-02: 初回登録
