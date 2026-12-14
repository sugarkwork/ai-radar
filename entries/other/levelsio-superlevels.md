---
name: "SuperLevels"
genre: "other"
url: "https://github.com/levelsio/superlevels"
repo: "levelsio/superlevels"
license: "MIT"
stars: 579
language: "JavaScript"
created: "2026-04-23"
updated: "2026-11-24"
forks: 68
open_issues: 10
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 8
size_kb: 2032
archived: false
flags: ["unverified"]
risk_notes: "データがローカルに留まるというREADMEの説明には、Music Recognizerが利用者の操作とAPIキー提供時に音声の短いクリップをACRCloudへ送信する例外がある。音楽認識にはACRCloudの無料アカウント登録と利用者自身のAPIキーが必要。記載されたプライバシーや機能の実用性は独立に検証していない。"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/RoundtableSpace/status/2121570087207588333"]
fetched_at: "2026-12-14T22:49:33.648461+00:00"
---

# SuperLevels

## 出来ること

- 公式READMEは、タブの自動整理、サイト別ダークモード、Xの表示テーマとボットブロック、JavaScript切替、Cookie同意バナーの非表示、サイト別CSS編集、YouTubeの推薦表示の抑制、Cookie編集、リダイレクト履歴、ピクチャーインピクチャー、JSON整形、Google検索・画像向け機能などを掲載している。音楽認識機能はACRCloudを使い、利用者が「Listen」を押して自身のAPIキーを設定した場合に限り、短い音声クリップを送信すると説明している。

## 目的・背景

- 作者のREADMEは、複数の拡張機能をまとめ、ソースコードを監査・改変できるパッケージとして紹介している。プライバシーについては、データはローカルに保存され、分析・追跡・phone-homeはないと説明する一方、音楽認識では利用者の操作とAPIキー提供を条件にACRCloudへ音声を送信する例外を記載している。これらはREADME上の作者の説明であり、独立した監査結果ではない。

## 依存関係

- READMEによると、音楽認識にはACRCloudのアカウントと利用者自身のAPIキーが必要で、認識時には短い音声クリップをACRCloudへ送る。その他の依存関係は添付READMEに記載がない。

## 実行条件

- README記載の導入先はChrome拡張機能管理画面。Chromeで `chrome://extensions/` を開き、Developer modeを有効にして、Load unpackedから展開した `superlevels` フォルダを選ぶ。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリをダウンロードまたはcloneして展開する。
2. Chromeで `chrome://extensions/` を開く。
3. Developer modeを有効にする。
4. Load unpackedをクリックし、`superlevels` フォルダを選ぶ。

この手順は公式READMEに記載されている。インストール後の動作は独立に確認していない。

## 変更履歴

- 2026-12-14: 初回登録
