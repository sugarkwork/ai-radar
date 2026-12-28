---
name: "ComfyUI-Code2Video"
genre: "video-gen"
url: "https://github.com/jtydhr88/ComfyUI-Code2Video"
repo: "jtydhr88/ComfyUI-Code2Video"
license: "GPL-3.0"
stars: 40
language: "Python"
created: "2026-12-26"
updated: "2026-12-28"
forks: 4
open_issues: 1
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 97790
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ren_ai_coach/status/2137441202920173618"]
fetched_at: "2026-12-28T07:19:55.956174+00:00"
---

# ComfyUI-Code2Video

## 出来ること

- ComfyUIノードを使って、テキスト・図形・画像・動画・字幕・グラフ・シェーダー・3Dシーンなどのレイヤーを組み合わせ、モーショングラフィックスや短編動画を作成できます。キーフレーム、エフェクト、マスク、トランジション、音声にも対応するとREADMEに記載されています。構成全体をH.264 MP4（音声ミックス込み）または透過WebMにレンダリングでき、フレームやレイヤーをIMAGE / MASKとして出力できます。

## 目的・背景

- READMEでは、動画構成をComfyUIのノードとして扱い、生成画像・動画・音声・深度マップなどを同じワークフロー内で利用する仕組みとして説明しています。3DはglTF / GLB、OBJ、STL、PLYなどに対応し、Blenderが同じコンピューターにあればCyclesで同じシーンをパストレースできるとしています。

## 依存関係

- README記載のネイティブレンダラーはSkia、HarfBuzz、GLSLエフェクト用ANGLE、3D用pygfx、Lottie用ThorVGを使用します。Headless Chromeは第2のバックエンドとして記載されています。BlenderはCyclesによる3Dシーンのパストレーシングに使う場合に必要です。

## 実行条件

- READMEでは、レンダリングは既定でPython上のネイティブレンダラーで実行し、Headless Chromeを別バックエンドとして説明しています。Blenderが同じコンピューターにインストールされている場合、Cyclesでシーンをパストレースできます。個別の対応OS、バージョン、ハードウェア要件は提示されたREADME本文から確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 提示されたREADME本文には具体的な導入・実行コマンドや最短の操作手順は確認できません。

## 変更履歴

- 2026-12-28: 初回登録
