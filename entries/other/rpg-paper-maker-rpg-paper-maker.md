---
name: "RPG Paper Maker"
genre: "other"
url: "https://github.com/RPG-Paper-Maker/RPG-Paper-Maker"
repo: "RPG-Paper-Maker/RPG-Paper-Maker"
license: "unknown"
stars: 784
language: "TypeScript"
created: "2017-06-08"
updated: "2026-12-21"
forks: 84
open_issues: 18
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 122457
archived: false
flags: ["unverified"]
risk_notes: "非商用利用向けに無料とREADMEに記載されていますが、ライセンスはAPI上unknownです。利用条件の詳細は確認できていません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2122328848935399550"]
fetched_at: "2026-12-22T01:43:22.801502+00:00"
---

# RPG Paper Maker

## 出来ること

- 公式READMEによると、シンプルなインターフェースで、2Dスプライトや3Dオブジェクトを使った3D世界のゲームを制作できます。編集器はゲームに関連するJSONファイルを管理し、Game-Scriptsがそれらを解釈してゲームを実行します。別リポジトリのGame-Scripts-BuildはJavaScript版で、ブラウザーで使え、コンパイルせずにリアルタイム編集できると説明されています。Basic-Ressourcesには画像や音楽などの基本素材が含まれます。

## 目的・背景

- ゲーム制作エンジンです。READMEではWebブラウザー、Windows、Linux、macOS向けとされています。

## 依存関係

- READMEに記載された技術はReact、TypeScript、HTML/CSS、JSON、three.js、Howler.js、Electron.jsです。ビルド手順ではNode.jsを前提とし、単体で実行するための動的ライブラリやバイナリは独立したDependenciesリポジトリにあると説明されています。

## 実行条件

- 開発版のビルド手順は、Node.jsを用意し、リポジトリでnpm install、npm run update-mods、npm startを実行します。デスクトップ版の確認では先にnpm run build-electronを実行し、続いてnpm run electronを実行します。WindowsではGit Bashを推奨しつつ、PowerShellも利用可能とREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 開発版を起動する場合、公式READMEの手順は次のとおりです。

```bash
npm install
npm run update-mods
npm start
```

デスクトップ版を起動する場合は、ビルド後に次を実行します。

```bash
npm run build-electron
npm run electron
```

実行確認は行っていません。

## 変更履歴

- 2026-12-22: 初回登録
