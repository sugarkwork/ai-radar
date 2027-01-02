---
name: "PlantUML"
genre: "other"
url: "https://github.com/plantuml/plantuml"
repo: "plantuml/plantuml"
license: "LGPL-3.0"
stars: 13501
language: "Java"
created: "2010-11-04"
updated: "2027-01-01"
forks: 1308
open_issues: 606
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 1634051
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/0xclayo/status/2126314354060431783"]
fetched_at: "2027-01-02T03:55:51.404743+00:00"
---

# PlantUML

## 出来ること

- テキスト記述からシーケンス図、クラス図、状態図などのUML図を生成できる。READMEにはJSON、YAML、ネットワーク図、ガントチャート、マインドマップなどの非UML図も挙げられている。

## 目的・背景

- 複雑なシステムの情報を、テキスト記述から図として表現するためのコンポーネント。

## 依存関係

- 利用時の依存関係は添付READMEに明記されていない。ソースからのビルド方法としてGradleまたはAntが記載されている。

## 実行条件

- 添付READMEには一般利用時のOSや実行環境の条件は明記されていない。ブラウザー向け出力についてはTeaVMでJavaScriptにコンパイルしてクライアント側で実行する説明がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ブラウザー向け出力の手順として、公式READMEはリポジトリをcloneし、`./gradlew clean teavm -Pfast`を実行して生成された`plantuml.js`と`viz-global.js`を利用プロジェクトへコピーする方法を掲載している。

## 変更履歴

- 2027-01-02: 初回登録
