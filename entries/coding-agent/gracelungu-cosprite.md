---
name: "CoSprite"
genre: "coding-agent"
url: "https://github.com/gracelungu/cosprite"
repo: "gracelungu/cosprite"
license: "MIT"
stars: 141
language: "JavaScript"
created: "2026-11-29"
updated: "2026-12-10"
forks: 17
open_issues: 0
commits_30d: 23
commit_cadence: "daily"
commits_90d: 26
size_kb: 21491
archived: false
flags: ["unverified"]
risk_notes: "提供されたREADMEは途中で切れているため、後半の機能や条件は確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2129946532707549187"]
fetched_at: "2027-01-02T09:49:01.815285+00:00"
---

# CoSprite

## 出来ること

- Claude Code、Codex、Gemini CLI、OpenCodeを利用してゲームアセットを作成・編集し、変更をエディターにライブ表示して確認できます。レイヤー、フレーム、タグ、オニオンスキン、タイムライン、シーン構成、パレットを備え、PNG・スプライトシート・GIFへの出力に対応するとREADMEに記載されています。スプライト、画像、音声、動画、マップ、3D・ボクセルモデルなどをプレビューできます。

## 目的・背景

- ゲームアートをエージェントと共同制作し、作業中のアセットを確認・整理しながら細かな修正を行うためのローカルエディター／ゲームアセット作業環境です。

## 依存関係

- Node.js 20以上とgitが必要です。エージェント機能には対応CLIのいずれかと、そのCLIでのサインインが必要です。画像・動画生成には対応プロバイダーのAPIキー、またはREADME記載のCodex CLI経由の利用方法が必要です。動画アニメーションと動画クリップの読み込みにはffmpegが任意で必要です。

## 実行条件

- macOS、Linux、Windowsに対応。WindowsではPowerShellまたはWindows Terminalを使用し、WSLも利用できます。READMEの手順はリポジトリをcloneしてnpm install、npm startを実行するものです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のコマンド: `git clone https://github.com/gracelungu/cosprite && cd cosprite && npm install && npm start`。起動後、チャットで作りたいアセットを依頼し、必要に応じて参照アセットを選択します。

## 変更履歴

- 2027-01-02: 初回登録
