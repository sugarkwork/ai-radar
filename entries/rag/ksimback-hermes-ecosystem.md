---
name: "Hermes Atlas"
genre: "rag"
url: "https://github.com/ksimback/hermes-ecosystem"
repo: "ksimback/hermes-ecosystem"
stars: 1392
forks: 124
open_issues: 62
size_kb: 1604807
language: "HTML"
created: "2026-04-08"
updated: "2026-12-28"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/GitTrend0x/status/2130512820752031817"]
fetched_at: "2026-12-28T23:18:14.679101+00:00"
---

# Hermes Atlas

## 出来ること

- READMEによると、Hermes Agentのツール、スキル、連携機能などをカテゴリ別に掲載するカタログを提供する。検索・並べ替え・絞り込み、GitHubスター数の表示、最近のスター増加に基づくトレンド表示があり、「Ask the Atlas」は調査資料と公式ドキュメントのミラーを根拠にHermes Agentについて回答する。これらはREADMEに記載された機能で、独立した動作確認はしていない。

## 目的・背景

- Hermes Agent周辺で増えているコミュニティ製のスキル、プラグイン、連携機能、デプロイ用テンプレート、フォークなどを見つけやすくするためのコミュニティ編集型ディレクトリ。READMEは12カテゴリと厳選項目・利用例ガイドを掲載すると説明している。

## 依存関係

- README記載の構成は、Vanilla HTML/CSS/JavaScript、Vercelの静的配信とサーバーレス関数、Redis Cloud、Nous PortalのLLM、OpenAI text-embedding-3-smallによる埋め込み、BM25とコサイン類似度を組み合わせた検索。ローカルでテスト、ページ生成、APIエンドポイントを扱う場合はnpm依存関係のインストールが必要とされている。

## 実行条件

- 静的サイトはリポジトリのルートをHTTPサーバーで配信してプレビューする。READMEではindex.htmlを直接開くと/assets/のパスが動作せず、APIエンドポイントはVercelへのデプロイ時にのみ動作すると説明している。チャットと埋め込みにはNOUS_API_KEY、キャッシュと履歴にはREDIS_URLが必要。スター更新用のCRON_SECRETなど、用途別の環境変数もREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、リポジトリをcloneし、プロジェクトディレクトリへ移動してnpm installを実行する。その後、npx serve .でルートを配信し、表示されたURLを開いて静的サイトをプレビューする。APIエンドポイントやチャットを使う場合は、README記載の環境変数とVercel等の実行環境が別途必要。

## 変更履歴

- 2026-12-28: 初回登録
