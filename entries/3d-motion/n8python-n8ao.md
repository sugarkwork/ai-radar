---
name: "N8AO"
genre: "3d-motion"
url: "https://github.com/N8python/n8ao"
repo: "N8python/n8ao"
license: "CC0-1.0"
stars: 535
language: "JavaScript"
created: "2023-05-12"
updated: "2026-12-17"
forks: 37
open_issues: 4
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 28
size_kb: 95006
archived: false
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/shmidtqq/status/2121675115372925080"]
fetched_at: "2026-12-21T09:56:50.848023+00:00"
---

# N8AO

## 出来ること

- Three.jsの描画にスクリーンスペース・アンビエントオクルージョン（SSAO）を追加する。READMEでは、遮蔽される隅や隙間を暗くし、奥行き感を出す用途を説明している。半径、減衰、強度、色を調整できる。

## 目的・背景

- 作者は、奥行きの手がかりが弱く平坦に見える3Dシーンへの利用を推奨している。時間方向の安定性と制作者による調整を重視した実装と説明している。

## 依存関係

- READMEは互換性確保のためthreeとpostprocessingを環境に用意するよう指定している。npmまたはCDNを利用できる。

## 実行条件

- Three.jsの深度バッファへの書き込みが必要。pmndrs/postprocessingではN8AOPostPassの前にRenderPassを追加する。後段でガンマ補正する場合は重複を避けるよう設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm install n8ao` を実行し、threeとpostprocessingを用意する。
2. `import { N8AOPass } from "n8ao"` で読み込む。
3. `const composer = new EffectComposer(renderer);` を作成する。
4. `const n8aopass = new N8AOPass(scene, camera, width, height); composer.addPass(n8aopass);` を追加する。
5. 必要に応じて `n8aopass.configuration.aoRadius` と `intensity` を調整する。

## 変更履歴

- 2026-12-22: 初回登録
