---
name: "cinecode"
genre: "coding-agent"
url: "https://github.com/zakariaf/cinecode"
repo: "zakariaf/cinecode"
license: "MIT"
stars: 45
language: "JavaScript"
created: "2026-11-08"
updated: "2026-11-19"
forks: 8
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 31
size_kb: 167180
archived: false
flags: ["unverified"]
risk_notes: "機能・作例・制作時間などはREADMEに記載された作者側の説明で、独立した実機検証は未実施。Gemini TTSの利用にはGEMINI_API_KEYが必要。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/cutetoxicguy/status/2123136662486020338"]
fetched_at: "2026-12-24T07:27:08.391027+00:00"
---

# cinecode

## 出来ること

- JSON形式のストーリーボードをもとに、セット、キャラクター、カメラ、字幕、音声を含むアニメーション映画をMP4にレンダリングするツールキット。READMEによると、コードで描画・合成し、音声にはGemini TTSを使う。各ショットのコンタクトシート、ステージングや編集上の問題を調べるlint、音声付きアニマティックを用意してから本レンダリングへ進める。

## 目的・背景

- 映画制作を、脚本と構造化ストーリーボードからレビュー可能な段階を踏んで組み立てる。作者のREADMEには、キャラクターやセット、ショット内の動作・カメラ・台詞などを定義し、コンタクトシートやアニマティックで確認してから完成版を出力する流れが説明されている。

## 依存関係

- README記載のnpm依存は`@napi-rs/canvas`。音声生成にはGemini TTSと`GEMINI_API_KEY`が必要。音声生成以外はオフラインで動作するとREADMEに記載。

## 実行条件

- Node.js 20以上が必要。ミックス、アニマティック、レンダリングには`ffmpeg`と`ffprobe`をPATH上に用意する。依存関係は`npm install`で導入する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstartに沿って、`npm install`後に`node bin/cinecode.mjs new films/my-film`でひな形を作成し、`check`で検証、`plan`でショット一覧を確認、`sheet`でコンタクトシート、`animatic`でプレビューを出力する。音声を付ける場合は`GEMINI_API_KEY`を設定して`voice`を実行し、最後に`render`で映画を出力する。

## 変更履歴

- 2026-12-24: 初回登録
