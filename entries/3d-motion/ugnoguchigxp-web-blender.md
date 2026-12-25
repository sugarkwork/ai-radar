---
name: "Forma Studio · Web Blender"
genre: "3d-motion"
url: "https://github.com/ugnoguchigxp/web-blender"
flags: ["unverified"]
risk_notes: "READMEのCLI編集例ではJSON末尾に余分な } がある。掲載する最短手順ではこの例を省いた。サーバーには認証機能がなく、作者は外部へのポート転送を避けるよう案内している。AI連携機能の直接利用では設計情報や画像等がOpenAIに送信され、複数回のAPI呼び出しが発生する。"
repo: "ugnoguchigxp/web-blender"
stars: 2
forks: 0
open_issues: 0
size_kb: 62309
language: "TypeScript"
created: "2026-12-12"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 15
commits_90d: 15
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2133457164815794446"]
fetched_at: "2026-12-25T06:00:57.485760+00:00"
---

# Forma Studio · Web Blender

## 出来ること

- ブラウザとCLIで同じ3Dモデルを編集し、部品の寸法・接触・傾きを検査できる。READMEではGLB、PNG、STL、3MF、OBJ、STEPの出力、PNGによる質感設定、GLBアニメーションの再生を案内している。Blenderの.blendまたは未圧縮GLBから配布用GLBを作るコマンドもある。

## 目的・背景

- 作者は、寸法や接触条件を確認しながら形状を編集し、AIが提案した候補の四面図と実測値を比較して採用版を履歴に残す用途を説明している。手動編集にはBlender本体やAPIキーは不要。

## 依存関係

- Git、Bun、WebGL 2対応ブラウザが必要。READMEによるとReact、Three.js、Hono、SQLiteを使用し、形状計算ではSculta（sculta-3d@0.4.6、GPL-3.0-or-later）を別プロセスで呼び出す。.blend入力時はBlenderが必要。GLBパックのプレビューにはChromiumを使用する。

## 実行条件

- 作者はBun 1.4.4とChromiumで動作を確認したと記載している。サーバーは127.0.0.1で待ち受け、作品と履歴を.web-blender/studio.sqliteに保存する。AI連携はMCPクライアントへの登録、またはOpenAI APIキーと画像入力・関数呼び出しに対応するモデル名の設定が必要。コードと作例はMIT。依存パッケージには各ライセンスが適用される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Git、Bun、WebGL 2対応ブラウザを用意し、READMEのコマンドを実行する。
```sh
git clone https://github.com/ugnoguchigxp/web-blender.git
cd web-blender
bun install --frozen-lockfile --ignore-scripts
bun run dev
```
ブラウザで初期のスマホスタンドを表示し、左の部品一覧でrestを選ぶ。右のangleを15から20に変えてEnterを押す。変更履歴に新しい版が追加される。CLIで検査する場合は別のターミナルで `bun run wb check examples/stand.forma --expect examples/stand.json` を実行し、JSONのreport.checksを確認する。

## 変更履歴

- 2026-12-25: 初回登録
