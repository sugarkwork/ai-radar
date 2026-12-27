---
name: "Stencil"
genre: "coding-agent"
url: "https://github.com/fav-devs/stencil"
repo: "fav-devs/stencil"
license: "MIT"
stars: 9
language: "TypeScript"
created: "2026-09-17"
updated: "2026-10-07"
forks: 2
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 330
archived: false
flags: ["unverified"]
risk_notes: "READMEでは開発初期で一部に粗さがあると作者が述べている。実用性や再現性は独立確認していない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Karloeb0/status/2131234267078550009"]
fetched_at: "2026-12-27T21:35:29.689702+00:00"
---

# Stencil

## 出来ること

- テキスト、画像、SVG、ステッカー、GIF、描画要素の編集、図形や画像フレーム、切り抜き、フィルター、エフェクト、背景除去に対応するとREADMEに記載。複数ページの画像・カルーセル・動画プロジェクト、レイヤー操作、PNG・カルーセルZIP・ブラウザー側MP4の書き出しも挙げられている。

## 目的・背景

- 作者はSociona内の機能として作ったエディタから再利用可能なコアを抽出し、独立したローカル優先版として公開したと説明している。構造化ドキュメントと検証付き編集コマンドにより、人とエージェントが同じ編集履歴を扱える設計。

## 依存関係

- README記載の構成要素はNext.js 16、React 19、TypeScript、Zod、Fabric.js、IndexedDB、Mediabunny、ブラウザーのメディアAPI、ONNX Runtime Web、Web Workers、Tailwind CSS、Radix primitives。ローカル実行にはNode.js 22以降、pnpm 10が必要。

## 実行条件

- モダンブラウザーでIndexedDB、Canvas、Web Workerが利用可能であること。READMEの手順はリポジトリをcloneし、pnpm install、pnpm devを実行するもの。通常のエディタ利用にアカウント、ホストバックエンド、AIプロバイダーは不要と説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `git clone https://github.com/fav-devs/stencil.git`、`cd stencil`、`pnpm install`、`pnpm dev`。

## 変更履歴

- 2026-12-27: 初回登録
