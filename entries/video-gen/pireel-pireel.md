---
name: "Pireel"
genre: "video-gen"
url: "https://github.com/pireel/pireel"
flags: ["unverified"]
risk_notes: "READMEでは自然言語の対応範囲（日本語を含む）が確認できません。また、実行に必要なNode.jsやpnpmのバージョンは記載されていません。"
repo: "pireel/pireel"
stars: 1604
forks: 144
open_issues: 3
size_kb: 45285
language: "TypeScript"
created: "2026-07-20"
updated: "2026-12-18"
archived: false
license: "AGPL-3.0"
commits_30d: 1
commits_90d: 100
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RealMarvelX/status/2122328770023432700"]
fetched_at: "2026-12-22T02:32:23.243900+00:00"
---

# Pireel

## 出来ること

- 公式READMEによると、キャンバス、タイムライン、文字起こし、字幕、アセット、AIチャット、編集ツールを備えた動画編集ワークベンチです。MP4、またはPremiere ProとDaVinci Resolve向けのタイムラインを出力できます。ローカルでの素材読み込み、編集、プレビュー、書き出しは独立して動作すると説明されています。

## 目的・背景

- 単独で実行することも、アプリに埋め込むこともできるオープンソースのAI動画エディターとして公開されています。READMEでは、接続済みの制作ワークフローを提供するホスト製品と、公開Agentコネクターを別に案内しています。

## 依存関係

- 埋め込み時はホスト側でTailwind v4、`@pireel/ui/theme.css`、`@pireel/studio-ui/studio.css`を読み込みます。AIチャット、文字起こし、生成、永続化などのサービスはホスト側が提供します。中国語表示フォント、効果音、背景除去・強力なノイズ低減用モデルは、完全なセットを使う場合にホスト側で配信する必要があります。

## 実行条件

- READMEの例では、リポジトリをcloneし、`corepack enable`、`pnpm install`、`pnpm dev`の順に実行します。AI機能を接続する場合は`StudioProviders`を使ってサービスを実装します。プラットフォームの認証情報はエディターに含まれず、外部Agent接続には任意の`bridgeUrl`ポートを使えます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ```bash
git clone https://github.com/pireel/pireel.git
cd pireel
corepack enable
pnpm install
pnpm dev
```

埋め込み例では`PireelEditor`を読み込み、`unavailableProviders()`を基に`chatEndpoint`と`request`を設定して表示します。チャットサービスなどの機能を使うには、ホスト側でサービスを実装して`StudioProviders`に設定します。

## 変更履歴

- 2026-12-22: 初回登録
