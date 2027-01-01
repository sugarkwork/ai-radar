---
name: "open3dbuilds"
genre: "other"
url: "https://github.com/open3dbuilds/open3dbuilds"
repo: "open3dbuilds/open3dbuilds"
stars: 100
forks: 12
open_issues: 2
size_kb: 25027
language: "TypeScript"
created: "2026-12-25"
updated: "2026-12-29"
archived: false
license: "MIT"
commits_30d: 37
commits_90d: 37
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/hsianghui/status/2138787162640556065"]
fetched_at: "2027-01-01T03:53:48.020400+00:00"
---

# open3dbuilds

## 出来ること

- 作者のREADMEによると、ブラウザー上で文章からパラメトリックなソリッド形状を作成し、Manifold-3D WebAssemblyによるCSG操作やReplicadのコード編集を行えます。READMEにはMuJoCo WASMによる物理シミュレーション、28種のFDMプリンター向け確認、3MF・STL・STEP AP242等への出力も記載されています。これらはREADME上の機能説明で、独立した実機検証結果ではありません。

## 目的・背景

- 作者は、文章で部品を記述して調整・検査・印刷へ進めるAI CADワークフローを、オープンソースでブラウザー上から使えるようにする目的を説明しています。

## 依存関係

- READMEのローカル起動手順ではNode.js 20以上とpnpmを指定しています。インストール時にCAD用WASMカーネルをpublic/wasmへコピーすると記載されています。

## 実行条件

- README記載の手順は、リポジトリをcloneし、pnpm install、pnpm devを実行して開発サーバーを起動するものです。AIモデルを使う操作にはプロバイダーのAPIキー設定が必要と説明されています。一方、例、スライダー、Replicadコード編集、物理機能、インポート・エクスポートはAPIキーなしで使えると作者は記載しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 20以上とpnpmを用意し、公式リポジトリをcloneしてプロジェクトディレクトリへ移動します。pnpm installの後にpnpm devを実行します。READMEは、起動後に7つのサンプルから操作を始められると案内しています。

## 変更履歴

- 2027-01-01: 初回登録
