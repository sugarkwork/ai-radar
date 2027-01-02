---
name: "motion-educator"
genre: "video-gen"
url: "https://github.com/zeative/motion-educator"
repo: "zeative/motion-educator"
license: "MIT"
stars: 177
language: "JavaScript"
created: "2026-11-14"
updated: "2026-12-11"
forks: 22
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 436607
archived: false
flags: ["unverified"]
risk_notes: "READMEはVisual templates節の途中で終わっており、後続の説明・依存条件・制限事項は確認できていない。READMEは他エージェントでの利用を未テストとしており、確認できる実例はClaude Codeによるもの。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/dextune/status/2130097526694973879"]
fetched_at: "2027-01-02T06:22:30.710529+00:00"
---

# motion-educator

## 出来ること

- エージェントスキルと映像エンジンを使い、トピックの事実を調査して絵コンテを作り、利用者の承認後に1080p60の解説映像を生成する。READMEは16種類のビジュアルテンプレート、字幕、ナレーション、音楽、効果音を説明している。全フレームをコードで生成し、ストック映像や動画生成モデルを使わないとの説明もある。これらはREADME上の機能説明で、独立した動作検証ではない。

## 目的・背景

- READMEの説明では、絵コンテを映像の時間・字幕などの基準にして、画面上の数値に出典と計算根拠を持たせる。字幕と映像だけでも内容が伝わる解説映像を作ることを目指している。

## 依存関係

- READMEに明記された手動制作手順の要件はNode.js 20以降、FFmpeg、numpyを含むPython 3、PlaywrightのChromium。LinuxでGPUがない場合はMesaのソフトウェアVulkanが必要と記載されている。音声生成手順ではELEVENLABS_API_KEYを使う。

## 実行条件

- READMEの手動制作手順では、リポジトリをcloneしてnpm installと音声素材取得スクリプトを実行し、doctor.mjsで環境を確認してから、作業領域作成、絵コンテ確認、必要に応じた音声生成、レンダリング、最終出力の順に進める。コマンド例は最短手順を参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone --depth 1 https://github.com/zeative/motion-educator && cd motion-educator`、`npm install && bash kit/audio/fetch.sh` を実行。2. `node kit/tools/doctor.mjs` で環境を確認。3. `node kit/tools/new.mjs ~/films moon-face --portrait` で作業領域を作成。4. `node kit/tools/storyboard.mjs films/moon-face --png` で絵コンテを確認。5. 必要なら `node kit/audio/voice.mjs films/moon-face --generate` でナレーションを生成。6. `node kit/tools/render.mjs films/moon-face --stills 1.5,4.2`、`node kit/tools/make.mjs films/moon-face` でレンダリング・出力する。コマンドと工程はREADME記載の手順であり、ここでは実行していない。

## 変更履歴

- 2027-01-02: 初回登録
