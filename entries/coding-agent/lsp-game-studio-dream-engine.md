---
name: "Dream Engine"
genre: "coding-agent"
url: "https://github.com/LSP-Game-Studio/dream-engine"
flags: ["unverified"]
risk_notes: "投稿にある「9,800棟の長安城」の実績は、添付READMEでは確認できません。README記載の機能・性能も独立実測ではありません。"
repo: "LSP-Game-Studio/dream-engine"
stars: 8
forks: 1
open_issues: 0
size_kb: 5039
language: "TypeScript"
created: "2026-12-08"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 10
commits_90d: 10
commit_cadence: "weekly"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/BeyondTheBoxCN/status/2135971230817857691"]
fetched_at: "2026-12-24T23:29:15.515898+00:00"
---

# Dream Engine

## 出来ること

- TypeScript製のWebGPU 3Dエンジンです。READMEは、ToonおよびPBRのシェーディング、環境マップ、ORM・法線マップ、地形、影、天候、植生、水、アニメーションなどを挙げています。また、ヘッドレスChromeを起動してPNGを保存し、`ready`・`error`・コンソール出力をJSONで得るツールを説明しています。これらはREADMEの記述であり、独立した実機検証ではありません。

## 目的・背景

- READMEによると、GUIエディターやシーン形式に依存せず、ゲームをTypeScriptとデータで扱い、エージェントがテキスト編集・コマンド実行・構造化出力の確認・画像閲覧で反復できるよう設計されています。

## 依存関係

- READMEは、各パッケージが`src/*.ts`を直接公開し、ビルド工程なしで利用できると説明しています。検査手順として`pnpm check`を挙げています。具体的な導入依存関係の全体は、このREADME抜粋だけでは確認できません。

## 実行条件

- README記載のブラウザー実行例は、WebGPU対応のデスクトップChromeまたはEdgeが対象です。ヘッドレス撮影ツールはChromeを使用します。その他のOS・環境条件は、このREADME抜粋では確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、リポジトリをゲーム側のリポジトリにgit submoduleとして追加し、AIコーディングエージェントに`AGENTS.md`を参照させます。ページ側に`window.__ready`を設定し、必要に応じて`window.__error`やゲームのtick/stepフックを用意します。ビジュアル変更後は`tools/shot/shot.mjs`で撮影し、PNGと出力を確認する手順です。

## 変更履歴

- 2026-12-24: 初回登録
