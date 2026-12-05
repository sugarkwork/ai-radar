---
name: "trompe"
genre: "image-gen"
url: "https://github.com/patch-gg/trompe"
repo: "patch-gg/trompe"
license: "Apache-2.0"
stars: 228
language: "TypeScript"
created: "2026-10-25"
updated: "2026-11-13"
forks: 21
open_issues: 1
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 5
size_kb: 50107
archived: false
flags: ["unverified"]
risk_notes: "費用・所要時間はREADME記載の目安で、独立した実測ではない。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/dextune/status/2119806969301360663"]
fetched_at: "2026-11-25T11:28:59.896773+00:00"
---

# trompe

> 出典の確認日時: 2026-11-25 11:28 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- プレイヤーが立てる場所などからカメラ位置を計画し、各視点の画像を画像モデルで描画して、レベルのUVテクスチャに投影・ベイクする。テクスチャまたはテクスチャ付きglTFを出力できる。READMEは、現実的な建物を数メートル以上離れて見る三人称・トップダウンのゲーム、トレーラー、大きな背景などを用途として挙げる。様式化された見た目には不向きで、地面を一枚のテクスチャで共有するため一人称視点の足元はぼけると説明している。

## 目的・背景

- 灰色のブロックアウトからゲームレベルの見た目を作るためのツール。READMEによると、カメラ計画・投影・ベイクはブラウザー上のGPUで行い、画像モデルの呼び出しにはfalを使う。

## 依存関係

- 画像生成にfalを使用し、モデル名としてFLUX 3 KleinとFibo 2 Editを記載。開発サーバー経由の利用ではFAL_KEYが必要。ヘッドレススクリプトにはPlaywrightとChromiumを使う。

## 実行条件

- 入力の独自GLBにはUVとY-upが必要。開発時はnpm install後にnpx playwright install chromium、FAL_KEY設定、npm run devを実行する。WindowsではANGLEのD3D11バックエンドを使うと説明。WSL2では付属スクリプトによりMesaのD3D12ドライバーを利用できる。Patchへの公開にはWindows PCでPatch Desktopを起動する条件がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- サンプルレベルを選ぶかUV付きのGLBを読み込み、希望する素材の見た目を記述して「Plan cameras」、続けて「Texture level」を実行する。生成後にテクスチャ付きGLBまたはテクスチャをダウンロードする。CLIではscripts/texture.mjsを使い、--plan-onlyでモデル呼び出しなしのカメラ計画と見積もりを確認できる。README記載では各ビューは1〜4セント、所要約10秒。

## 変更履歴

- 2026-12-05: 初回登録
