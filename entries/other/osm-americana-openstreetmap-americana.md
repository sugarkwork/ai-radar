---
name: "OpenStreetMap Americana"
genre: "other"
url: "https://github.com/osm-americana/openstreetmap-americana"
repo: "osm-americana/openstreetmap-americana"
license: "CC0-1.0"
stars: 253
language: "JavaScript"
created: "2021-05-20"
updated: "2026-12-24"
forks: 91
open_issues: 290
commits_30d: 33
commit_cadence: "daily"
commits_90d: 100
size_kb: 9267
archived: false
flags: ["unverified"]
risk_notes: "本候補に含まれるのはREADME本文のみ。INSTALL.mdのビルド・デプロイ手順や実行条件、依存関係の詳細は確認できていない。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2133291078425936366"]
fetched_at: "2026-12-25T17:42:31.433027+00:00"
---

# OpenStreetMap Americana

## 出来ること

- OpenStreetMapの地理データを表示する地図スタイル／レンダラー。道路・鉄道・水路を特徴に応じた線で区別し、道路標識風のルートシールドを表示する。複数ルートを持つ道路にも対応。世界各地の地名を優先言語と現地語で表示し、表示中の地物に応じた動的凡例を提供する。READMEは、地図を静的Webページとしてデプロイする方法やNPMパッケージ経由でWebアプリに統合する方法があると説明している。

## 目的・背景

- 北米の交通地図や道路地図の慣例を取り入れ、米国の地図利用者が求めるルートシールドや道路表現などを重視する、既存のOSM地図スタイルを補完するプロジェクト。READMEでは、地域コミュニティの協働や地図表現の実験も目的として挙げている。

## 依存関係

- READMEによると、ベクタータイル技術を使い、実行時にMapLibre stylesheetを生成する。地図内容はOpenMapTiles schema準拠のタイルに基づき、既定設定ではOpenStreetMap U.S. Tileserviceのタイルを利用する。全機能を使う場合は、ルートシールド用のAmericana Shield Rendererとローカライズラベル用のDiplomatをMapLibreプラグインとして導入する。詳細なパッケージ依存関係は添付READMEから確認できない。

## 実行条件

- READMEは、静的Webページとしてデプロイするか、NPMパッケージをWebアプリに統合できると説明している。また、世界全域をカバーするベクタータイルと互換性があるとしている。具体的なOS、Node.js等のバージョン、ビルド条件は添付READMEでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEが示す利用方法は、公開済みのインタラクティブ地図を開く、または公開済みMapLibre stylesheetを利用する方法。後者ではルートシールドや一部POIアイコンが欠け、ラベルが優先言語ではなく現地語、単位も現地単位になるという制約が記載されている。全機能を使う場合はShield RendererとDiplomatを導入する。自前ビルドの具体的手順はINSTALL.md参照だが、その本文は今回の入力に含まれない。

## 変更履歴

- 2026-12-25: 初回登録
