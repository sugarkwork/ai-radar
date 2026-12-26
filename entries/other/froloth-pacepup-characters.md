---
name: "PacePup Characters"
genre: "other"
url: "https://github.com/Froloth/pacepup-characters"
repo: "Froloth/pacepup-characters"
license: "MIT"
stars: 0
language: "unknown"
created: "2026-12-15"
updated: "2026-12-15"
forks: 0
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 3938
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2136937600695115990"]
fetched_at: "2026-12-26T22:32:28.149562+00:00"
---

# PacePup Characters

## 出来ること

- PacePup向けのオリジナルキャラクターパック4種（Boksili、Leo、Pipo、Momo）を掲載。カタログから各パックのcharacter.jsonとプレビューを参照できます。デスクトップ用アニメーションフレームは160×160ピクセル、メニューバー用フレームは44×36ピクセルです。

## 目的・背景

- PacePup用キャラクターパックのギャラリーと、新しいパックを作成するための仕様・手順を提供しています。

## 依存関係

- READMEはPacePup Forgeを使う方法を案内しています。Swiftコマンドでビルド、検証、アトラス生成を行います。

## 実行条件

- READMEにOSやSwiftの対応バージョンは明記されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- オリジナルアートを用意し、9ポーズを3×3グリッドで描画します。PacePup Forgeでスターターシートを処理するか同等のPNGを作成し、character.jsonをスキーマに沿って記述します。JSON Schema Draft 2020-12のバリデーターとForge validatorで検証し、アトラスを確認します。README記載のコマンドは `swift run pacepup-forge build-all --raw-dir fixtures/raw_sheets --out-repo ../pacepup-characters`、`swift run pacepup-forge validate --repo ../pacepup-characters`、`swift run pacepup-forge atlas --repo ../pacepup-characters --out ../pacepup-characters/docs/catalog_atlas.png` です。

## 変更履歴

- 2026-12-26: 初回登録
