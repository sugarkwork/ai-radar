---
name: "Asset Forge"
genre: "3d-motion"
url: "https://github.com/jackdamnielzz/asset-forge"
repo: "jackdamnielzz/asset-forge"
license: "unknown"
stars: 13
language: "JavaScript"
created: "2026-10-23"
updated: "2026-10-23"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 16
size_kb: 1519
archived: false
flags: ["unverified"]
risk_notes: "ライセンスはGitHubの取得情報で確認できず不明。README記載の機能・Godot 4.6でのテスト状況は作者の説明であり、独立した実測ではない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-12"
first_seen: "2026-12-12"
sources: ["https://x.com/dextune/status/2121294525066838389"]
fetched_at: "2026-12-12T01:19:10.047797+00:00"
---

# Asset Forge

## 出来ること

- READMEによると、AIから呼び出せる107個のコマンドを備え、ゲーム向けの小物・キャラクター・レベル素材などを作成する。3Dモデルから4方向または8方向のピクセルアート用スプライトシートを生成でき、Godot 4向けに衝突形状やアニメーション、SpriteFrames、TileSetsを出力するほか、.glb、.png、.aseprite形式に対応すると説明されている。これらはREADME上の機能説明。

## 目的・背景

- ゲーム用アセットの作成を目的とする、Blenderに似た小規模な制作ツールとしてREADMEで紹介されている。ゲームエンジンではなく、作った素材をゲームエンジンで利用する位置づけ。

## 依存関係

- README記載の起動要件はNode.js 20以上と、描画に使うGoogle ChromeまたはMicrosoft Edge。外部AIサービス連携は任意で、利用者自身のAPIキーを使うと説明されている。

## 実行条件

- READMEのQuick startでは、リポジトリをcloneし、npm installの後にnpm startを実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順:
```bash
git clone https://github.com/jackdamnielzz/asset-forge.git
cd asset-forge
npm install
npm start
```
Node.js 20以上とGoogle ChromeまたはMicrosoft Edgeが必要とされている。

## 変更履歴

- 2026-12-12: 初回登録
