---
name: "world360"
genre: "3d-motion"
url: "https://github.com/rsael/world360"
repo: "rsael/world360"
license: "MIT"
stars: 64
language: "Python"
created: "2026-12-10"
updated: "2026-12-11"
forks: 6
open_issues: 0
commits_30d: 18
commit_cadence: "weekly"
commits_90d: 18
size_kb: 38719
archived: false
flags: ["unverified"]
risk_notes: "8K出力、6DoF、VR対応などの説明はREADMEの記載に基づくもので、独立した実機検証はしていない。画像生成の利用条件・料金は各バックエンドに依存し、READMEだけでは確定できない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132120858659533090"]
fetched_at: "2026-12-26T23:34:25.556027+00:00"
---

# world360

## 出来ること

- プロンプトまたは既存の360°写真から、8K/2Kパノラマ、時間帯別リライト、ステレオ深度、法線、オクルージョン補完、発光・空マスク、6面スカイボックス、Radiance形式のHDRI（.hdr）を含む環境パックを作るとREADMEに記載。Three.jsビューアには分割比較表示とWebXR VRの説明がある。BlenderはHDRI/IBLの利用先として挙げられている。

## 目的・背景

- AI coding agentから利用するスキルとして、特定の画像生成APIやベンダーに固定せず、利用可能なバックエンドを選ぶ設計とREADMEは説明している。画像生成を使わず、手持ちの360°写真・レンダーを処理する方法も記載されている。

## 依存関係

- README記載: Node.js 20以上（npmパッケージ不要）、Python 3.10以上、numpy、Pillow。3D深度・法線マップにはonnxruntimeが任意で必要で、初回実行時にDepth Anything V2 Base ONNXを自動キャッシュすると説明。

## 実行条件

- README記載のローカル例はリポジトリをcloneし、npx serve . で配信してビューアを開く手順。スキルの導入方法として、Universal Agent Skills CLIで npx skills add rsael/world360、または skills/world360/ を対応エージェントのスキルディレクトリへコピーする方法がある。画像生成を行う場合は、エージェント内蔵/MCP画像ツール、OpenRouter、Gemini、OpenAI互換APIのいずれかを利用する記載。APIの料金・利用条件はこのREADMEでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: `git clone https://github.com/rsael/world360.git`、`cd world360`、`npx serve .`。スキル導入は `npx skills add rsael/world360`。生成時の例として `/world360` コマンドを提示している。

## 変更履歴

- 2026-12-26: 初回登録
