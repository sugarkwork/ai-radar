---
name: "RallyBench: Trollvei 84"
genre: "3d-motion"
url: "https://github.com/matthewthedude/rallybench"
flags: ["unverified"]
risk_notes: "unverified。性能値は作者の報告。実用性・再現性は未確認。低性能GPUでの動作は作者も十分に試していない。"
repo: "matthewthedude/rallybench"
stars: 98
forks: 20
open_issues: 2
size_kb: 266792
language: "TypeScript"
created: "2026-12-22"
updated: "2026-12-23"
archived: false
license: "MIT"
commits_30d: 14
commits_90d: 14
commit_cadence: "weekly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/KOF97AI/status/2135603412356268143"]
fetched_at: "2026-12-23T22:11:03.446392+00:00"
---

# RallyBench: Trollvei 84

## 出来ること

- 作者によると、WebGPUで湿地の森林を走る1.5 kmのラリーコースを描画する。雨滴とワイパーのGPUシミュレーション、毎秒480ステップの車両物理、走行音の合成、リプレイを備える。

## 目的・背景

- Blender Cyclesで制作した45秒の映像をブラウザーゲームに展開した作品。作者は外景と車内を別レイヤーで描画し、事前計算した照明とリアルタイム照明を組み合わせたと説明している。

## 依存関係

- Node.js 22.18以上とnpm。完成済みデータがpublic/assetsにあるため、実行にBlenderや映像制作プロジェクトは不要。ランキング機能以外にサーバー部分はなく、ランキングなしでもゲームは動作するとREADMEに記載されている。

## 実行条件

- デスクトップPC、キーボードまたはゲームパッド。Chrome/Edge 113以上、Safari 26、Firefox 141（Windows）または147（Apple Silicon Mac）が作者記載の対象。LinuxはIntelで144、NVIDIAのWayland環境で147から。初回ロードは約220 MB。コードはMIT、モデル・テクスチャ・音声データ・画像はCC BY 4.0。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は以下。
```sh
git clone https://github.com/matthewthedude/rallybench
cd rallybench
npm install
npm run dev
```
Wまたは↑で加速、A/Dまたは←/→で操舵、Sまたは↓でブレーキ。静的ファイルの生成には `npm run build` を使い、出力先は `dist/`。

## 変更履歴

- 2026-12-23: 初回登録
