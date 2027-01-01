---
name: "Pixel Physics Icebreaker"
genre: "other"
url: "https://github.com/dominonotesexpert/pixel-physics-icebreaker"
repo: "dominonotesexpert/pixel-physics-icebreaker"
license: "MIT"
stars: 0
language: "HTML"
created: "2027-01-01"
updated: "2027-01-01"
forks: 0
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 9992
archived: false
flags: ["unverified"]
risk_notes: "機能・対応環境・依存関係・MITライセンスの説明は提供されたREADMEの記述に基づき、独立した実行確認はしていません。README記載のブラウザー動作、60 FPS、移植性や再現性は未確認です。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/BeyondTheBoxCN/status/2139008486713286834"]
fetched_at: "2027-01-01T17:16:44.820541+00:00"
---

# Pixel Physics Icebreaker

## 出来ること

- READMEによると、Planck.js/Box2DのWeldJointで氷板の破壊を表現するブラウザー実験室があり、分割表示、衝撃波、6層の表示切替、物理パラメーター調整、操作モード、解像度切替を備えます。Godot 4向けのGDScriptとシェーダー、C++17のオフライン参照レンダラーも含むと説明されています。

## 目的・背景

- READMEは、事前に格子状に切られた氷や水の抵抗がないように見える氷板の挙動を課題として挙げ、破壊・浮力・水の抵抗・波・飛沫などを組み合わせた2D/2.5Dの実装例として説明しています。

## 依存関係

- README記載のブラウザー版はPlanck.jsを内包し、外部CDN依存なし。オフラインC++17参照レンダラーのローカル再現にはNode.js 18以降、C++17コンパイラー、ffmpeg、ImageMagick 7、Python 3が必要とされています。

## 実行条件

- READMEによると、ブラウザー実験室はデスクトップまたはモバイルのブラウザーで利用でき、index.htmlをオフラインで開く方法も記載されています。オフラインレンダラーはシェルスクリプトで実行する手順が示されています。これらの動作条件は独立確認していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの「Local Reproduction」では、要件を用意したうえで `chmod +x render_offline.sh`、続けて `bash render_offline.sh` を実行する手順が示されています。ブラウザー版はREADME記載のGitHub Pages URLを開く方法と、`index.html`を開く方法が記載されています。

## 変更履歴

- 2027-01-01: 初回登録
