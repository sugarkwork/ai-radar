---
name: "ruptures"
genre: "other"
url: "https://github.com/deepcharles/ruptures"
flags: ["unverified"]
risk_notes: "元投稿はチャット活動の急増検出に利用すると紹介していますが、READMEで確認できるのは一般的な非定常信号の変化点検出機能です。チャットデータへの適用手順やクリップ候補の順位付けはREADMEに記載がなく、この用途での実用性・再現性は未確認です。"
repo: "deepcharles/ruptures"
stars: 2146
forks: 218
open_issues: 61
size_kb: 11459
language: "Python"
created: "2018-01-20"
updated: "2026-12-22"
archived: false
license: "BSD-2-Clause"
commits_30d: 6
commits_90d: 6
commit_cadence: "weekly"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RealMarvelX/status/2124892344566583475"]
fetched_at: "2026-12-27T15:10:35.807280+00:00"
---

# ruptures

## 出来ること

- 非定常信号を分析・分割し、変化点を検出するPythonライブラリ。READMEには、カーネル変化点検出を使う基本例があります。

## 目的・背景

- 信号の変化点検出手法を、統一されたインターフェースと拡張可能な構成で利用できるようにするライブラリです。

## 依存関係

- READMEの基本例ではmatplotlibとrupturesをimportしています。インストール手順は公式ドキュメントに案内されていますが、README本文には依存関係の一覧はありません。

## 実行条件

- READMEのバッジにはPython 3.10、3.11、3.12、3.13、3.14が掲載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、matplotlibとrupturesをimportし、`rpt.pw_constant(...)`で信号を生成、`rpt.Pelt(model="rbf").fit(signal)`で検出器を作成し、`algo.predict(pen=10)`で変化点を推定、`rpt.display(...)`と`plt.show()`で表示します。

## 変更履歴

- 2026-12-27: 初回登録
