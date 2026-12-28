---
name: "Kinoform"
genre: "eval"
url: "https://github.com/nurikw3/kinoform"
repo: "nurikw3/kinoform"
license: "MIT"
stars: 7
language: "TypeScript"
created: "2026-12-24"
updated: "2026-12-24"
forks: 1
open_issues: 1
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 15956
archived: false
flags: ["unverified"]
risk_notes: "README記載の比較評価は作者による報告で、独立検証ではありません。README自身も評価対象が30シーン、エラー検出例が7シーンと少なく、採点に使ったモデルのばらつきがあると説明しています。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Machinedelusion/status/2137354594946879817"]
fetched_at: "2026-12-28T18:16:07.916363+00:00"
---

# Kinoform

## 出来ること

- Three.jsシーンを実行してフレームを記録し、時間経過に沿って画面外、遮蔽、貫通、浮遊、照明不足、静止を検査します。問題を時間範囲と修正案付きで報告し、対象オブジェクトの位置や移動などの情報も出力します。カメラ経路の修正案を計算する機能があり、AIなしで実行できます。Claude Code向けプラグインやMCPサーバーとしても利用できます。

## 目的・背景

- 作者は、AIが生成したThree.jsアニメーションでは物理挙動が正しくてもカメラが対象を捉え損なうなど、コードの実行エラーだけでは見つけにくい問題があるとして、このツールを説明しています。README記載の比較では、30シーン全体の平均スコア差は評価モデルのばらつきの範囲内で、エラーを検出した7シーンでは改善が大きかったと作者が報告しています。サンプル数が少なく、評価モデル自体にも採点の揺れがあるとREADMEに記載されています。

## 依存関係

- Node.js 26が必要です。ストーリーボード機能にはGoogle Chromeが必要です。通常のThree.jsページ検査ではChromeを起動します。

## 実行条件

- README記載の導入手順は `git clone https://github.com/nurikw3/kinoform.git`、`cd kinoform`、`npm install`、`npm run dev` です。シーンの検査は `node cli/lint.ts path/to/scene.ts [--json]`、カメラ修正案の計算は `node cli/fix.ts path/to/scene.ts [--json]`、既存ページの検査は `node cli/page.ts <ページURL> --subject ball --duration 6`、ストーリーボード作成は `node cli/storyboard.ts path/to/scene.ts [--out sheet.png] [--frames 6]` と説明されています。Claude CodeプラグインにはClaude Code 2.1.275以降が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 26を用意し、READMEのQuick startにあるclone、`npm install`、`npm run dev`を実行します。シーン検査は `node cli/lint.ts bowling-before` のようにCLIから呼び出せます。Claude Codeでは `/plugin install kinoform --marketplace nurikw3/kinoform` で導入するとREADMEに記載されています。

## 変更履歴

- 2026-12-28: 初回登録
