---
name: "Procedural Island Skills"
genre: "3d-motion"
url: "https://github.com/proyecto26/procedural-island-skills"
repo: "proyecto26/procedural-island-skills"
license: "MIT"
stars: 30
language: "JavaScript"
created: "2026-12-28"
updated: "2026-12-31"
forks: 2
open_issues: 0
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 8
size_kb: 18845
archived: false
flags: ["unverified"]
risk_notes: "READMEによると動作確認はMacのみで、スマートフォンは未テスト。READMEに記載の性能値はApple M2 Max・Chrome・1920×1080での作者報告であり、独立実測ではない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/dextune/status/2138183310216143109"]
fetched_at: "2026-12-31T07:04:03.216038+00:00"
---

# Procedural Island Skills

## 出来ること

- READMEでは、レシピとseedから山、川、滝、橋、海岸、村、建物、樹木、クジラ、時間帯ごとの照明を含む3D島を生成すると説明されている。同じレシピとseedで同一の世界を生成する設計。Walkモードでは建物に入り、近づくとドアが開き、階段で上階へ移動できる。WebGPUまたはWebGL 2で描画する。

## 目的・背景

- コーディングエージェントに、レシピとseedから詳細な3D世界を作らせるためのAgent SkillとThree.jsエンジン。READMEにはClaude Code、OpenAI Codex、Cursor、GitHub Copilot CLIなど、Agent Skillsを読み込むエージェントで利用できるとある。

## 依存関係

- エンジンはthree.js 0.188とWebGPURendererを必要とする。Live wallpaper機能はThreeRTを使い、Apple silicon搭載Macでのビルドが必要とREADMEに記載。

## 実行条件

- README記載のエンジン起動手順は、エンジンのディレクトリで `pnpm install && pnpm dev`。WebGPUはChrome、EdgeなどChromium系ブラウザーで利用し、WebGL 2はそれ以外の環境でも使う構成。作者はMac上でChromeとSafariのWebGPU、およびChrome、Safari、FirefoxのWebGL 2を試したと記載。スマートフォンは未テスト。高品質設定では作者報告で1フレームあたり210万〜530万三角形、Apple M2 Max・Chrome・1920×1080で5〜9 ms。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Agent Skills対応エージェントへの導入は `npx skills add proyecto26/procedural-island-skills`。エンジン単体を試す場合は `skills/procedural-worlds/assets/engine` に移動して `pnpm install && pnpm dev` を実行する。

## 変更履歴

- 2026-12-31: 初回登録
