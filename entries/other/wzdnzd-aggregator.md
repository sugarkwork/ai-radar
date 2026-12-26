---
name: "Aggregator"
genre: "other"
url: "https://github.com/wzdnzd/aggregator"
repo: "wzdnzd/aggregator"
license: "Apache-2.0"
stars: 8127
language: "Python"
created: "2019-06-10"
updated: "2026-12-09"
forks: 5808
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 3
size_kb: 1190781
archived: false
flags: ["unverified"]
risk_notes: "無料プロキシの継続性や安定性はREADMEで保証されていない。READMEの簡易手順にはGitHubトークンを使ったGistへの出力例がある。公開プロキシの安全性・プライバシーは確認されていない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Chenfacai0/status/2132106514349654414"]
fetched_at: "2026-12-26T23:41:55.190081+00:00"
---

# Aggregator

## 出来ること

- READMEでは、Telegram、GitHub、Google、Yandex、Twitterなど複数のソースからプロキシ情報を収集し、プロキシの稼働状況や品質を確認して、Clash、V2Ray、SingBoxなどの形式へ変換する機能を説明している。保存先としてGitHub Gist、PasteGG、Imperialなどを挙げ、プラグインによる収集先の拡張にも触れている。これらはREADMEの機能説明であり、独立した動作検証結果ではない。

## 目的・背景

- READMEでは、複数の場所からプロキシ資源を収集・検証・集約し、クライアント向け形式へ変換するための無料プロキシプール構築ツールとして紹介されている。

## 依存関係

- READMEの謝辞は、サブスクリプション変換の中核としてSubconverter、プロキシテストエンジンとしてMihomoを挙げている。必要な依存パッケージの全一覧は、添付READMEの範囲では確認できない。

## 実行条件

- READMEにはPythonでの実行例がある。簡易収集例は `python subscribe/collect.py -g username/gist-id -k your-github-token -t clash v2ray singbox`。完全機能版の例は設定JSONを用意し、`PUSH_TOKEN`を設定して `python subscribe/process.py -s my-config.json` を実行する。Pythonの必要バージョンやOS要件は添付READMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 簡易例では、GitHub Gistのユーザー名／IDとGitHubトークンを指定して `subscribe/collect.py` を実行する。細かな収集ルールや複数グループ、保存先を設定する場合は、READMEの例に沿って設定ファイルを用意し、`PUSH_TOKEN`を設定して `subscribe/process.py -s 設定ファイル` を実行する。

## 変更履歴

- 2026-12-26: 初回登録
