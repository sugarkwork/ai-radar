---
name: "Astra Motion Studio"
genre: "3d-motion"
url: "https://github.com/monkeyteamvip/astra-motion-studio"
repo: "monkeyteamvip/astra-motion-studio"
license: "MIT"
stars: 1
language: "CSS"
created: "2026-12-26"
updated: "2026-12-26"
forks: 0
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 1065
archived: false
flags: ["unverified"]
risk_notes: "手順と機能説明はREADMEの記載に基づく未検証情報。実用性・再現性、個々のツールの現行仕様、依存関係の組み合わせは独立確認していない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/thegreatest_sv/status/2136825106500628489"]
fetched_at: "2026-12-26T20:23:48.258600+00:00"
---

# Astra Motion Studio

## 出来ること

- READMEでは、映像・アニメーション・3Dグラフィックス・VFX向けのツール群をエージェントから利用する個人用制作スタジオとして紹介。エージェントがツールを選び、導入し、シーンを書き、レンダリング結果を確認する構成を説明している。13の主要ツールと8つの追加ツールを掲載。これはリポジトリ作者による説明で、動作の独立検証はしていない。

## 目的・背景

- 動画、3Dシーン、アニメーション投稿、字幕制作などを、エージェントと複数の制作ツールを組み合わせて進めるためのツール案内と手順を提供する。

## 依存関係

- READMEの前提条件はNode.js 22.19以上、FFmpeg、Python 3.9以上、Codex CLI。スターターJS依存としてthree、gsap、motion、react-three-fiber、dreiを挙げる。制作内容に応じてHyperFrames、Remotion、Whisper、Demucs、Kokoro、Manimなどを使う記述がある。個別のバージョン互換性はREADMEから確認できない。

## 実行条件

- README記載のクイックスタートは、リポジトリをcloneし、`bash scripts/setup.sh --check`で導入状況を確認、`bash scripts/setup.sh --install-js`でスターターJS依存を導入、`bash scripts/setup.sh --install-skills`でCodex・Claude Code向けスキルを導入した後、エージェントを起動する手順。続いて`CODEX_PROMPT.md`のマスタープロンプトを使う案内がある。OS別の対応範囲はREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEの案内に従いリポジトリをcloneして移動する。2. `bash scripts/setup.sh --check`を実行する。3. 必要に応じて`--install-js`と`--install-skills`を実行する。4. Codex CLIまたはClaude Codeで開き、`CODEX_PROMPT.md`のマスタープロンプトを使って制作内容を指定する。実際の実行・再現性は未確認。

## 変更履歴

- 2026-12-26: 初回登録
