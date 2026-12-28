---
name: "Lokii"
genre: "other"
url: "https://github.com/huangy7/lokii"
repo: "huangy7/lokii"
license: "MIT"
stars: 315
language: "Rust"
created: "2026-10-02"
updated: "2026-12-28"
forks: 22
open_issues: 0
commits_30d: 75
commit_cadence: "daily"
commits_90d: 100
size_kb: 13444
archived: false
flags: ["unverified"]
risk_notes: "「ネット接続なし・データ収集なし」は提示されたREADMEで確認できない。検索速度とメモリ使用量は作者の説明で、独立した実測ではない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/fhwofjow51260/status/2125205136045904127"]
fetched_at: "2026-12-28T02:30:55.115183+00:00"
---

# Lokii

## 出来ること

- macOS上でファイル名などを即時検索する。READMEには部分一致、ワイルドカード、正規表現、曖昧検索、パス検索、拡張子・サイズ・更新日時フィルター、簡体字・繁体字の相互検索と中国語ピンイン検索が記載されている。グローバルショートカット、Quick Look、Finderでの表示にも対応すると説明されている。

## 目的・背景

- macOSで「Everything」のようなファイル検索体験を提供することを目的とするネイティブアプリ。READMEはRustのmmapインデックス、Swift/AppKit UI、FSEventsによる変更追跡を採用技術として挙げ、数百万ファイルでの検索速度とメモリ使用量について作者の説明を掲載している。

## 依存関係

- READMEではRust製の検索コアとSwift/AppKitのUIをUniFFIで接続すると説明している。利用者側で必要な追加依存関係は提示されたREADMEから確認できない。

## 実行条件

- README記載の対応環境はmacOS 13以降。Apple SiliconとIntel向けのDMG配布が案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Homebrewを使う場合は `brew tap huangy7/tap` の後に `brew install --cask lokii`。または公式ReleasesからMacのアーキテクチャに合うDMGを取得し、`Lokii.app`をApplicationsフォルダへ移す。

## 変更履歴

- 2026-12-28: 初回登録
