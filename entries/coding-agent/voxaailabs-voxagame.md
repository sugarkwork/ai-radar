---
name: "VoxaGame"
genre: "coding-agent"
url: "https://github.com/VoxaAILabs/VoxaGame"
flags: ["unverified"]
risk_notes: "自動プレイテストや各機能の実用性は独立検証していません。READMEでは設定画面の言語切替を英語・簡体字中国語と説明していますが、日本語UIの有無は確認できません。"
repo: "VoxaAILabs/VoxaGame"
stars: 44
forks: 5
open_issues: 0
size_kb: 178026
language: "TypeScript"
created: "2026-12-10"
updated: "2026-12-23"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/cutetoxicguy/status/2133713862474043396"]
fetched_at: "2026-12-24T22:03:40.789910+00:00"
---

# VoxaGame

## 出来ること

- Three.jsの3Dゲーム、Phaserの2Dゲームを制作・調整するローカル向けスタジオです。Godot 4は任意連携として記載されています。READMEによると、ライブプレビュー、操作感の調整、LAN用QRコードでのスマートフォン共有に対応し、GLB最適化、テクスチャ、Voxa3Dの自動リギング・アニメーション、ambientCGのPBR/HDRIも案内されています。これらはREADMEに記載された機能で、独立した動作確認はしていません。

## 目的・背景

- READMEは、アイデアからプレイ可能な2D・3Dゲームを一つのウィンドウで作成・調整・プレイテストするローカル向けスタジオと説明しています。AI編集は隔離コピーでビルドし、デスクトップおよび模擬スマートフォンのプレイテスト後に改訂を反映する、と作者が説明しています。

## 依存関係

- README記載の基本要件はNode.js 22.19以上、pnpm 10.x、ローカルのChromium系ブラウザーです。Voxa3D、ElevenLabs、Gemini TTS、Godot 4、外部エージェントは任意連携として記載されています。

## 実行条件

- READMEはmacOSとWindowsを対象OSとして掲げています。基本手順はリポジトリをcloneし、`pnpm install`、`pnpm build`を実行してから`pnpm --dir apps/desktop start`で起動するものです。READMEでは設定画面で英語と簡体字中国語を切り替えられるとしています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：`git clone https://github.com/VoxaAILabs/VoxaGame.git` → `cd VoxaGame` → `pnpm install` → `pnpm build` → `pnpm --dir apps/desktop start`。自動プレイテストにはローカルのChromium系ブラウザーが必要とされています。

## 変更履歴

- 2026-12-24: 初回登録
