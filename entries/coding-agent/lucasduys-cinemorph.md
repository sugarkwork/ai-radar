---
name: "Cinemorph"
genre: "coding-agent"
url: "https://github.com/LucasDuys/cinemorph"
repo: "LucasDuys/cinemorph"
license: "unknown"
stars: 14
language: "JavaScript"
created: "2026-05-02"
updated: "2026-05-04"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 19626
archived: false
flags: ["unverified"]
risk_notes: "READMEと提供されたリポジトリ情報ではライセンスを確認できません。利用・再配布条件は不明です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/CY160909/status/2130082643244875814"]
fetched_at: "2027-01-02T06:28:11.645840+00:00"
---

# Cinemorph

## 出来ること

- Vite + Reactで作るライブデッキを、ブラウザーで操作・再生できます。READMEは出力先として、PowerPoint Morph付きの編集可能なPPTX、Playwrightとffmpegを使うMP4、ライブReactデッキを挙げています。

## 目的・背景

- READMEでは、デッキを単一の制作物として扱い、ライブ再生、動画、PowerPointの各形式へ展開するツールと説明しています。

## 依存関係

- README記載の構成はVite、React 18、Tailwind、motion/reactです。MP4書き出しではPlaywrightとffmpegを使います。プラグインはClaude CodeのCLIを起動し、Claude Codeサブスクリプションを利用すると説明されています。

## 実行条件

- READMEのクイックスタートは、リポジトリを取得して`plugin`を`~/.claude/plugins/cinemorph`へコピーし、Claude Codeを再起動した後、生成したデッキのディレクトリで`bun install`と`bun run dev`を実行する手順です。`claude` CLIがPATH上に必要と記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリをcloneし、`plugin`を`~/.claude/plugins/cinemorph`へコピーします。2. Claude Codeを再起動し、`/cinemorph new --from-example launch-cinematic-30s --out my-launch-video`を実行します。3. 生成先で`bun install`、`bun run dev`を実行します。書き出しは`/cinemorph export --all`でPPTX・MP4・speaker notesをまとめて実行できます。

## 変更履歴

- 2027-01-02: 初回登録
