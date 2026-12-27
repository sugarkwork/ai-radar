---
name: "Hermes Web Search Plus"
genre: "agent-framework"
url: "https://github.com/robbyczgw-cla/hermes-web-search-plus"
repo: "robbyczgw-cla/hermes-web-search-plus"
license: "MIT"
stars: 455
language: "Python"
created: "2026-03-17"
updated: "2026-12-16"
forks: 41
open_issues: 6
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 26
size_kb: 11637
archived: false
flags: ["unverified"]
risk_notes: "投稿の「回答すべてに出典が付き、幻覚しない」という効果はREADMEで確認できないため、効果としては記載しない。セルフホスト設定でも抽出はKeenableの公開 tier を使い、レート制限がありSLAはないとREADMEに記載。プロバイダーごとの料金・利用条件は個別確認が必要。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2131600013708980392"]
fetched_at: "2026-12-27T14:19:55.725747+00:00"
---

# Hermes Web Search Plus

## 出来ること

- Hermesから `web_search_plus` でWeb検索し、`web_extract_plus` で指定URLのページ内容を取得するプラグイン。READMEには複数プロバイダーの設定、検索時の自動切替、SearXNGとKeenableを使うセルフホスト向けプリセットが記載されている。

## 目的・背景

- READMEは、HermesエージェントのWeb検索とページ読み取りを改善する用途として説明している。検索結果や抽出内容が回答の正確性を保証するという独立した検証は示されていない。

## 依存関係

- コアプラグインはPython 3.10以上。セルフホスト向けプリセットではSearXNGインスタンスの設定が必要。README記載の構成では抽出にKeenableの公開tierを利用する。

## 実行条件

- Hermesにプラグインをインストールして有効化し、`hermes web-search-plus setup` でプロバイダーを設定する。プロバイダーによってAPIキーが必要。セルフホスト向けプリセットは検索に設定済みのSearXNGとキーレスのKeenableを使い、抽出側の公開tierにはレート制限がありSLAはない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `hermes plugins install robbyczgw-cla/hermes-web-search-plus --enable` を実行し、続けて `hermes web-search-plus setup`。`hermes web-search-plus status` でプロバイダーの状態を確認し、インストール後にCLIを再起動するかゲートウェイへ `/restart` を送る。

## 変更履歴

- 2026-12-27: 初回登録
