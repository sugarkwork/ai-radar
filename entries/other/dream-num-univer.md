---
name: "Univer Office SDK"
genre: "other"
url: "https://github.com/dream-num/univer"
repo: "dream-num/univer"
license: "Apache-2.0"
stars: 32665
language: "TypeScript"
created: "2022-09-29"
updated: "2026-12-16"
forks: 2850
open_issues: 182
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 186762
archived: false
flags: ["unverified"]
risk_notes: "投稿はオープンソース部分に「文書編集」も含むと述べているが、READMEではリポジトリのApache-2.0対象としてSheetsとDocsの編集能力を確認できる一方、Server SDK、商用Web SDKプラグイン、商用AI SDK拡張は別配布・別ライセンスとされる。投稿にある星数と「一日で495星増加」は取得済みメトリクスおよびREADMEから確認できないため、本文の裏付け済み情報として扱わない。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/GitTrend0x/status/2121762627445473534"]
fetched_at: "2026-12-16T18:46:27.243445+00:00"
---

# Univer Office SDK

## 出来ること

- Univerは、自社製品にOffice機能を組み込むためのSDK。公式READMEによると、このリポジトリにはWeb SDKのコア実装として、コンテンツモデル、プラグインと依存関係の管理、コマンドシステム、数式・描画エンジン、Facade API、UI基盤、SheetsとDocsの編集機能が含まれる。Sheetsにはセル書式、数式、フィルター、並べ替えなど、Docsにはリッチテキスト編集、段落書式、リストなどが挙げられている。機能はプラグイン／プリセットで構成し、READMEのQuick startはSheets Core presetを使う。サーバー側のリアルタイム共同編集、編集履歴、Officeファイル入出力を提供するServer SDKと、商用拡張は別配布・別ライセンス。

## 目的・背景

- 既存のアプリケーションに表計算・文書編集などのOffice機能を組み込み、アプリケーション自身のデータや権限と接続するためのSDK。READMEでは、既存のエージェントもオープンソースAPIを利用でき、モデルやツールのオーケストレーションはアプリケーション側が用意すると説明している。

## 依存関係

- READMEの抜粋から、個別のパッケージ依存関係は確認できない。利用する機能に応じてプラグイン／プリセットを組み合わせる構成。

## 実行条件

- Web SDKを中心とするリポジトリ。README抜粋には対応OS、実行環境のバージョン、詳細な依存関係は示されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: READMEの日本語版へのリンクがあるが、アプリ内機能の日本語入出力対応はREADME抜粋では確認できない。（出典: https://github.com/dream-num/univer）

## 最短手順

- 公式READMEにはQuick startへの導線があり、Sheets Core presetを使ってオープンソースの表計算エディターを始める手順が案内されている。取得したREADME本文の範囲に具体的なコマンドやコードは含まれていないため、ここでは再掲できない。

## 変更履歴

- 2026-12-16: 初回登録
