---
name: "Blender Design Anchor (BDA)"
genre: "coding-agent"
url: "https://github.com/fy1375/Blender-Design-Anchor"
repo: "fy1375/Blender-Design-Anchor"
license: "GPL-3.0"
stars: 16
language: "Python"
created: "2026-12-08"
updated: "2026-12-13"
forks: 1
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 10324
archived: false
flags: ["unverified"]
risk_notes: "README記載の比較値はBridgeBot Alpha 0.2での単一のペア観測であり、一般的な効果を示すものではない。実用・再現性は独立に確認していない。README添付文面は末尾が途中で切れているため、取得できた記載に限定した。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/CY160909/status/2130821286414651882"]
fetched_at: "2026-12-28T06:52:54.478811+00:00"
---

# Blender Design Anchor (BDA)

## 出来ること

- Blenderでオブジェクト、面、表面上の点、3Dカーソル位置を選んで変更内容を記述し、接続したローカルAIエージェントへタスクを送信する。READMEによると、エージェントは編集後の新しい.blendをBlenderへ返す。画像、PDF、置き換え用3Dファイルの添付にも対応するとREADMEは説明している。

## 目的・背景

- 編集位置を文章だけで説明する代わりに、Blender上で対象や空間位置を直接指定し、オブジェクト参照・座標と変更依頼を一緒に渡すことを目的としている。投稿者は、AIに正確な対象参照や空間座標を渡せる点を評価している。

## 依存関係

- READMEはBlenderと、Codex・Antigravity・Claude CodeなどのローカルAIエージェントとの連携を案内している。通信にはローカルファイルキューとPython CLIを使い、独立したバックエンドや大型サーバーは不要と説明している。個別の依存パッケージ一覧は取得したREADME範囲で確認できない。

## 実行条件

- README記載の必要条件はBlender 4.5以上。初回設定ではGitHub Releasesから拡張機能ZIPとbda_setup.pyを取得し、対応エージェントにインストールと接続を依頼する手順が示されている。OS別の詳細な対応条件は取得したREADME範囲で確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHub Releasesからblender_design_anchor-*.zipとbda_setup.pyを取得する。2. Codex、Antigravity、Claude Codeのいずれかに両ファイルのパスを伝え、「install and connect BDA」と依頼する。3. Blenderで「open BDA and connect my active model」と伝え、対象オブジェクト・面・表面点・3Dカーソル位置を選ぶ。依頼を入力してConfirm Item、Submitの順に操作する。4. 同じチャットで「receive BDA task」と伝え、返された.blendをBlenderで確認する。

## 変更履歴

- 2026-12-28: 初回登録
