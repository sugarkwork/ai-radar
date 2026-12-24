---
name: "Remotion Superpowers"
genre: "video-gen"
url: "https://github.com/DojoCodingLabs/remotion-superpowers"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿は19個の無料skillsやBlender Skillsを含む制作一式として紹介しているが、このリポジトリのREADMEは15 skillsと記載し、Remotion向け動画制作を説明している。Blender用skillsや3Dキャラクター制作機能はREADMEに記載されていない。 READMEでは15 skillsと記載。Remotion向け動画制作ツールであり、Blender用スキルや3D制作機能はREADMEで確認できない。任意の外部APIキーが必要で、利用料金や各サービスの条件はREADME本文だけでは確定できない。READMEの機能説明は作者の記載で、独立した実機検証ではない。"
repo: "DojoCodingLabs/remotion-superpowers"
stars: 229
forks: 44
open_issues: 4
size_kb: 431
language: "Shell"
created: "2026-02-09"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 2
commits_90d: 11
commit_cadence: "monthly"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Y0urDumble/status/2136159544203939858"]
fetched_at: "2026-12-24T21:34:36.667651+00:00"
---

# Remotion Superpowers

## 出来ること

- READMEによると、Remotion上の動画制作をコーディングエージェントから支援する。音声合成、音楽・効果音、ストック映像・写真、AI画像・動画クリップ、映像解析、字幕、トランジション、生成動画のAIレビューを組み合わせる。作者は「One prompt in, a finished MP4 out」と説明しているが、成果物の品質や一貫した完成を独立検証したものではない。

## 目的・背景

- Remotionの公式Agent Skillsを基盤に、動画に必要な素材生成・取得、タイミング調整、字幕、レビューなどを連携させるプラグインとして説明されている。

## 依存関係

- READMEはNode.js 22.18以上を要求し、RemotionおよびElevenLabsの公式skillsをセットアップで導入すると説明している。機能によりReplicate、TwelveLabs、Pexels、ElevenLabs等のAPIキーを設定する。全機能に必要なキーや各サービスの料金条件はREADME本文だけでは一律に特定できない。

## 実行条件

- Claude Code、Codex、Gemini CLI、Cursor、GitHub Copilotなどでの導入方法がREADMEに記載されている。Cursor等ではskillsの導入に加えてMCP設定と各サーバーの環境変数設定が必要。動画プロジェクトのルートからエージェントを起動する手順が案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、まず`/setup`で依存関係・Remotionプロジェクト・skills・APIキー・MCPサーバーを設定し、次に`/create-video`または自然文で動画を依頼する。プレビューを確認してからMP4をレンダリングし、必要に応じて`/review-video`でレビューと再レンダリングを行う。

## 変更履歴

- 2026-12-24: 初回登録
