---
name: "ReSeam-Skill"
genre: "3d-motion"
url: "https://github.com/hamsterjiang23/ReSeam-Skill"
flags: ["unverified"]
risk_notes: "v0.1.0の説明に基づく。任意ツールには商用利用制限がある。BaseColorの検査では法線や他のチャンネル、対象レンダラーの適合性は確認できない。アシスタントがファイル内容やプレビューを外部プロバイダーへ送信する可能性がある。"
repo: "hamsterjiang23/ReSeam-Skill"
stars: 13
forks: 0
open_issues: 0
size_kb: 2480
language: "Python"
created: "2026-12-18"
updated: "2026-12-18"
archived: false
license: "MIT"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2134121346733158407"]
fetched_at: "2026-12-22T14:35:26.466427+00:00"
---

# ReSeam-Skill

## 出来ること

- パーツ単位のUV展開、島の配置、テクスチャ再ベイクをアシスタント経由で指示できる。READMEの青いドラゴン例では121島を18島に整理し、対応する翼面の共有により11領域を使用したと作者は説明している。

## 目的・背景

- AI生成モデルの分散したUVを、テクスチャの手描きや修正に使いやすい配置へ整理する。左右非対称の模様や目など、固有の情報を保持する部分を指定できる。

## 依存関係

- 導入にはuvを使用する。初回はPythonと固定された依存パッケージのダウンロードが発生する場合がある。任意バックエンドの利用条件は第三者ライセンスを確認する。

## 実行条件

- CodexまたはClaude Codeなどの対応ホストにローカルファイル・コマンドへのアクセスが必要。付属例はCPUで実行でき、Blenderやモデルチェックポイントは不要とREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- uvを導入し、Releasesからreseam-v0.1.0.zipを取得・展開する。SKILL.mdの隣でターミナルを開き、Codexなら `uv run --no-project --python 3.11 python -B install.py codex` を実行する。Claude Codeなら末尾を `claude` にする。新しいチャットで `$reseam` または `/reseam` を指定し、Relayデモを新規フォルダーで実行するよう依頼する。summary.json、steps/before、steps/after、steps/export/asset.glbを確認する。

## 変更履歴

- 2026-12-22: 初回登録
