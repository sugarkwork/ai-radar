---
name: "Blender Film Making with Claude Code"
genre: "coding-agent"
url: "https://github.com/manfye/blender-film-making"
repo: "manfye/blender-film-making"
license: "MIT"
stars: 38
language: "Python"
created: "2026-12-05"
updated: "2026-12-05"
forks: 2
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 57854
archived: false
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/dextune/status/2131569727596003644"]
fetched_at: "2026-12-27T12:55:33.809751+00:00"
---

# Blender Film Making with Claude Code

## 出来ること

- READMEによると、Claude Codeのskillsを使い、Pythonでモデル、マテリアル、照明、カメラ動作、音楽、効果音を生成して、BlenderのCyclesで短編アニメーションをレンダリングし、ffmpegでMP4にする構成。開始時に物語について質問に答え、`/start-blender-film`を実行する流れが案内されている。リポジトリには3本の完成例と、それぞれのソースコードが含まれる。これらの機能・成果はREADMEの説明であり、ここでは独立した動作確認をしていない。

## 目的・背景

- 短い物語の説明から、コードで作る3Dアニメーション短編を制作するClaude Code skillsの公開。READMEは、外部モデル・テクスチャ・サンプルをダウンロードせずに素材や音をコード生成する制作フローを説明している。

## 依存関係

- README記載の必要ツールはBlender 4.2以降（5.3でテストと記載）、drawtextを含む最近のffmpeg、Claude Code最新版。ターミナルから`blender`と`ffmpeg`を実行できる状態にする手順がある。

## 実行条件

- READMEは、十分なGPUを搭載したコンピューターを推奨し、Apple M2 Mac miniでテストしたと記載。Blenderとffmpegをターミナルから実行できることが前提。記載された動作条件はREADME上の説明で、他の環境での互換性は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：リポジトリをcloneしてディレクトリへ移動し、`claude`を起動。その中で`/start-blender-film`を入力し、主人公・出来事・場所・雰囲気・長さなどの質問に回答する。内容の確認後に`go`と伝えると、制作・レンダリング・レビュー・採点を行い、`films/<name>/<name>.mp4`へ出力する流れ。

## 変更履歴

- 2026-12-27: 初回登録
