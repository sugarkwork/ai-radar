---
name: "Blender Game Skills"
genre: "3d-motion"
url: "https://github.com/majidmanzarpour/blender-game-skills"
repo: "majidmanzarpour/blender-game-skills"
license: "MIT"
stars: 269
language: "Python"
created: "2026-09-24"
updated: "2026-12-03"
forks: 35
open_issues: 2
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 2
size_kb: 76
archived: false
flags: ["unverified"]
risk_notes: "unverified。手順の実用性・再現性は独立確認していない。READMEの説明と作者の提示する工程・評価方法を記載しており、独立した動作実証ではない。"
type: "repo"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/AKhomssi/status/2132994113536495944"]
fetched_at: "2026-12-17T05:25:14.594292+00:00"
---

# Blender Game Skills

## 出来ること

- READMEによると、Claude Code、Codex、Antigravity向けのAgent Skillsを提供し、Blenderでゲーム用アセットを作成する。掲載スキル「blender-image-to-3d」は、参照画像からキャラクター、建築物、乗り物、小道具などを作り、ブリーフから書き出し・受け入れ確認まで段階的に進める。

## 目的・背景

- 作者は、参照画像に基づくモデリングでは、誤った比率の上に細部を加えることが無駄な作業につながり、目視では見逃すずれを数値で検出できると説明している。各工程のゲートでレンダー比較や測定値を使う方針を示している。

## 依存関係

- README記載の推奨インストール方法はVercel Labsの`npx skills` CLIで、npx実行にはNode.js 22.20以降が必要。手動インストールではGitでリポジトリを取得してスキルのフォルダーをコピーする。Blenderやエージェントの個別バージョン要件はREADME抜粋からは確認できない。

## 実行条件

- READMEはClaude Code、Codex、Antigravityを対象エージェントとして挙げている。CodexとAntigravityはプロジェクト単位で`.agents/skills/`を共有する。スキルを利用する際は参照画像を添付またはパスで指定し、作りたいアセットや対象エンジンなどをプロンプトで伝える。実機での動作は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のCodex向け全プロジェクトへのインストール例は`npx skills add majidmanzarpour/blender-game-skills --skill blender-image-to-3d -g -a codex`。プロジェクト単位なら`-g`を省く。インストール後、参照画像を提示してアセット作成を依頼し、必要に応じてCodexで`$blender-image-to-3d`を明示する。READMEには、各工程で参照画像とのレンダー比較や測定値を確認し、書き出し後に空のBlenderシーンへ再インポートして確認する手順も記載されている。

## 変更履歴

- 2026-12-17: 初回登録
