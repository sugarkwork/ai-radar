---
name: "Three.js Cinematic Skill for Agents"
genre: "coding-agent"
url: "https://github.com/michaelheina/threejs-cinematic-skill-for-agents"
repo: "michaelheina/threejs-cinematic-skill-for-agents"
license: "MIT"
stars: 224
language: "JavaScript"
created: "2026-12-04"
updated: "2026-12-04"
forks: 27
open_issues: 1
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 5037
archived: false
flags: ["unverified"]
risk_notes: "デモの動作、実用性、再現性は独立に確認していない。4Kレンダリングや各種映像効果の説明はREADMEにある作者の記述で、独立実測ではない。"
type: "repo"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/s21walker/status/2130073318938366436"]
fetched_at: "2026-12-10T00:32:28.915520+00:00"
---

# Three.js Cinematic Skill for Agents

## 出来ること

- READMEによると、画像を参照してthree.jsのシネマティックなシーンを作るコーディングエージェント向けスキル。レンズ風の後処理、雲・光線・地形・素材表現、カメラ、音楽に合わせたショット編集、テスト、フレーム単位の4Kオフラインレンダリングなどの技法を扱う。作者は同梱デモをブラウザーでリアルタイム再生できる64秒のトレーラーと説明している。

## 目的・背景

- three.jsのデフォルト描画から、映画レンズで撮影したような見た目のシーン制作を支援することを目的とする。READMEでは、デモ制作でのレビューを通じて各種設定値を調整したと作者が説明している。

## 依存関係

- READMEの例ではNode.jsパッケージをnpmでインストールし、ビルド後に静的サーバーで配信する。オフライン動画の仕上げにはffmpegを使うと記載されている。詳細な依存パッケージやバージョンは、添付READMEからは確認できない。

## 実行条件

- README記載の例では、example/last-autumn-on-earthでnpm install、npm run buildを実行し、npx serve distで配信する。ライブデモはノートPCまたはデスクトップと十分なGPUの利用を推奨し、スマートフォンでも動作すると作者が記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeでは公式リポジトリをcloneし、skills/threejs-cinematic-scenesを~/.claude/skills/へコピーする。Codex、Cursorなどでは同フォルダーをプロジェクトにコピーし、AGENTS.md等に「For cinematic three.js work, follow skills/threejs-cinematic-scenes/SKILL.md and its references.」と記載する。次に画像を添付し、アスペクト比、静止画・カメラ移動・トレーラーの別、長さ、音楽の有無、対象ハードウェアを指定して依頼する。

## 変更履歴

- 2026-12-10: 初回登録
