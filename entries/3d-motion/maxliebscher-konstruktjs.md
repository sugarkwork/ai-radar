---
name: "KonstruktJS"
genre: "3d-motion"
url: "https://github.com/maxliebscher/KonstruktJS"
repo: "maxliebscher/KonstruktJS"
license: "MIT"
stars: 48
language: "JavaScript"
created: "2026-12-16"
updated: "2026-12-21"
forks: 10
open_issues: 0
commits_30d: 13
commit_cadence: "weekly"
commits_90d: 13
size_kb: 28927
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2134098894049148974"]
fetched_at: "2026-12-22T21:51:56.389727+00:00"
---

# KonstruktJS

## 出来ること

- Three.js向けに、経路・寸法・地形サンプルから庭園構造物のグループと名前付き部材の計画を生成する。READMEはフェンス、木造フレーム、橋、プール、遊具などを例示し、フェンスの支柱は垂直を保ち、横木は地形勾配に沿うと説明している。また、可動部を動かし、新しいクリアランスをモデル再構築なしで取得できるとしている。

## 目的・背景

- 傾斜地や庭園の地形に合わせた構造物をThree.jsシーンに配置し、部材単位で扱う用途を想定したライブラリ。READMEによると、同じジオメトリをブラウザー、worker、Node.jsで実行できる。

## 依存関係

- README抜粋ではThree.js向けであることを確認。具体的な依存パッケージ一覧はこの資料範囲に記載がない。

## 実行条件

- READMEはWebGL 2およびWebGPUを掲げ、ブラウザー、worker、Node.jsで同じジオメトリが動くと説明している。個別のバージョン要件は資料範囲に記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEはStudioで「Try swings」を選び、code panelを開いて操作コードをコピーする手順を案内している。ゲーム側でクロックを用意し、可動部の操作に利用する。

## 変更履歴

- 2026-12-22: 初回登録
