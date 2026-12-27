---
name: "Open Creative Agent"
genre: "agent-framework"
url: "https://github.com/GML-FMGroup/open-creative-agent"
repo: "GML-FMGroup/open-creative-agent"
license: "unknown"
stars: 273
language: "Python"
created: "2026-07-12"
updated: "2026-09-19"
forks: 19
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 44982
archived: false
flags: ["unverified"]
risk_notes: "READMEの作例・効果は作者による説明で、独立した実機検証は未確認です。ライセンス表示はPolyForm Noncommercial 1.0.0ですが、利用条件の詳細はこのREADME抜粋だけでは確認できません。Google AI Studio APIキーが必要で、無料枠の利用条件や上限は未確認です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Karloeb0/status/2131234267078550009"]
fetched_at: "2026-12-27T21:35:39.018381+00:00"
---

# Open Creative Agent

## 出来ること

- READMEによると、チャットで制作 brief を伝え、調査、デザイン知識、画像生成・編集、動画、記事、ポスター、Web/UIページを扱う20の専門エージェントに作業を割り振るローカル中心の制作環境です。結果はチャット横のtldrawキャンバスに表示され、会話で修正してダウンロードできます。作者はポスター、商品画像、イラスト記事、UIモックアップ、短い動画などの作例を掲載しています。作例と効果の独立検証は未確認です。

## 目的・背景

- READMEは、単一の画像プロンプトではなく、対象者・コピー・素材・制約を含むbriefを起点に、調査から生成・編集・レイアウト・描画までを一つの制作フローとして扱うことを目的として説明しています。

## 依存関係

- README記載の前提はPython 3.14以上、Node.jsとnpm、macOSまたはLinux、Google AI Studio APIキーです。Geminiで計画、文章、ページ生成、Nano-Banana画像生成を行えると記載されています。追加ツールには別のAPIキーが必要な場合があります。

## 実行条件

- READMEのQuick Startでは、リポジトリをcloneし、.env.templateを.envへコピーしてGOOGLE_API_KEYを設定し、scripts/start_local.shを実行します。初回起動時にPython・Web依存関係の導入とReact UIのビルドが行われます。アカウント不要・クラウドバックエンド不要というREADMEの説明がありますが、Google AI Studio APIキーは前提に挙げられています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone https://github.com/GML-FMGroup/open-creative-agent.git` を実行します。 2. `cd open-creative-agent` に移動します。 3. `.env.template` を `.env` にコピーして `GOOGLE_API_KEY` を設定します。 4. `./scripts/start_local.sh` を実行し、起動後にブラウザーで制作内容を入力します。

## 変更履歴

- 2026-12-27: 初回登録
