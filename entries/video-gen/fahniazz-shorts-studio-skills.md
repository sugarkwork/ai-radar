---
name: "Shorts Studio Skills"
genre: "video-gen"
url: "https://github.com/fahniazz/shorts-studio-skills"
flags: ["unverified"]
risk_notes: "再生数はREADME掲載の2026年12月3日時点の著者報告。独立確認はしていない。Gemini CLIのモデル駆動レンダリングは認証拒否により未確認と記載。"
repo: "fahniazz/shorts-studio-skills"
stars: 1031
forks: 139
open_issues: 4
size_kb: 21727
language: "TypeScript"
created: "2026-11-18"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 58
commits_90d: 62
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/aloneyue1988/status/2135389129747943540"]
fetched_at: "2026-12-22T15:02:22.380716+00:00"
---

# Shorts Studio Skills

## 出来ること

- cartoon-3d-shortで2Dキャラクターと3D世界を組み合わせた55〜70秒の縦動画を制作。captionsでナレーション同期の単語単位字幕を緑背景または任意のProRes 4444アルファ付きクリップとして出力。minecraft-shortsでMinecraft動画の脚本を作成し、minecraft-storyで約2分15秒のコードベースの物語動画を制作する。既定のMinecraft描画経路はゲーム起動不要で、READMEでは2K・60fpsを説明している。

## 目的・背景

- three.jsをRemotion内で使用し、各フレームをPCで描画する。READMEによればAI動画生成サービスやストック映像を使わず、脚本、カメラ、演技、音響などを編集できる制作工程を提供する。

## 依存関係

- 導入にはGitとNode.js 20以上。描画にはRemotionとthree.jsを使用する。Minecraftのテクスチャは同梱されず、所有するMinecraft Java EditionからPythonスクリプトで抽出する。任意のゲーム内収録経路にはRCON、Scarpet、ReplayModなどを使用し、minecraft-shortsの任意モードには別のツールキットが必要。

## 実行条件

- Claude Code、Codex、Gemini CLI向け。sharedはCodexとGemini CLIの共通スキル配置先、claudeはClaude Code用。既存スキルがある場合インストーラーはコピー前に停止する。Claude固有のサブエージェントとフックは別途設定が必要。

対応言語: minecraft-shortsの脚本は英語とインドネシア語。minecraft-storyの文書はインドネシア語と記載されているが、生成言語の対応範囲は不明。（出典: https://github.com/fahniazz/shorts-studio-skills）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitとNode.js 20以上を用意し、`git clone https://github.com/fahniazz/shorts-studio-skills.git`、`cd shorts-studio-skills`、`node install.mjs shared`の順に実行する。Claude Codeの場合は最後を`node install.mjs claude`にする。新しいセッションで `Use minecraft-shorts to outline a 30-second redstone explainer. Script only.` と依頼し、スキルが読み込まれることを確認する。動画制作には描画用の追加環境を準備する。

## 変更履歴

- 2026-12-22: 初回登録
