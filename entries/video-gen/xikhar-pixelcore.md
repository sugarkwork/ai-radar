---
name: "pixelcore"
genre: "video-gen"
url: "https://github.com/xikhar/pixelcore"
repo: "xikhar/pixelcore"
license: "MIT"
stars: 2249
language: "JavaScript"
created: "2026-12-04"
updated: "2026-12-05"
forks: 191
open_issues: 5
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 12572
archived: false
flags: ["unverified"]
risk_notes: "投稿者が比較したNeonとDeepSeek-V4.1-Flash-1017の動画生成品質、および配信での有用性は独立検証されていません。"
type: "repo"
added: "2026-12-09"
first_seen: "2026-12-09"
sources: ["https://x.com/gosrum/status/2130499807416611101"]
fetched_at: "2026-12-09T22:36:07.285264+00:00"
---

# pixelcore

## 出来ること

- READMEによると、pixelcoreはピクセルアートの静止画、ゲーム、映像、シームレスループ、ポスター、UI画面、アニメーションキャラクターの作成を支援するAgent Skillです。文章や写真、絵、ラフスケッチ、ゲーム画面、動画クリップなどを入力として挙げています。同梱のWebGL2エンジンはフレームを計算してパレットに合わせると説明されています。

## 目的・背景

- READMEは、スプライトシートを使わず、深度面・形状・材質・光・動きのプリミティブから各フレームを構成する方式を説明しています。ギャラリーにはエンジン出力と、画像モデルで生成後にピクセルグリッドへ合わせた画像が別々に表示されています。

## 依存関係

- READMEは、同梱エンジンを依存関係なしのWebGL2エンジンと説明しています。ツール群はNodeツールとされています。個別のツール実行に必要な環境やバージョンは、提供されたREADME本文では確認できません。

## 実行条件

- READMEのインストール例は `npx skills add xikhar/pixelcore`、全プロジェクト向けは `npx skills add xikhar/pixelcore -g`、Claude Code向けは `npx skills add xikhar/pixelcore -a claude-code` です。手動では `skills/pixelcore/` をClaude Codeの `~/.claude/skills/pixelcore/` またはエージェントのskillsフォルダーへコピーする手順が記載されています。READMEはWebGL2エンジンとNodeツールに言及していますが、実行環境の詳細条件は不明です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに記載の手順：1. `npx skills add xikhar/pixelcore` で現在のプロジェクトへインストールします。2. エージェントに平文で作りたいものを依頼し、題材・雰囲気・パレット・サイズ・長さなど希望を伝えます。3. 必要に応じて写真、絵、スケッチ、ゲーム画面、動画クリップを入力として用います。READMEには `new-project`、`record`、`build-single` などの同梱ツールも記載されています。

## 変更履歴

- 2026-12-09: 初回登録
