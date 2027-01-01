---
name: "jMonkeyEngine"
genre: "other"
url: "https://github.com/jMonkeyEngine/jmonkeyengine"
repo: "jMonkeyEngine/jmonkeyengine"
license: "BSD-3-Clause"
stars: 4394
language: "Java"
created: "2014-03-20"
updated: "2026-12-30"
forks: 1173
open_issues: 270
commits_30d: 16
commit_cadence: "weekly"
commits_90d: 99
size_kb: 1065114
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/dextune/status/2126262256895934528"]
fetched_at: "2027-01-01T08:02:57.397738+00:00"
---

# jMonkeyEngine

## 出来ること

- 3Dゲーム向けのクロスプラットフォームエンジン。コアライブラリはシーングラフ、アニメーション、レンダリング、数学機能を扱い、GUI、ネットワーク、物理、効果音、地形、アセット読み込みなどのライブラリを備える。NetBeans派生のウィンドウ型IDEも案内されている。

## 目的・背景

- Java開発者向けのオープンソース3Dゲームエンジン。READMEはv3.8.0を最新安定版として記載し、GitHubのmasterブランチは開発版で本番利用を意図していないと説明している。

## 依存関係

- エンジンの実行にはJava 11以上が必要。レンダリング等のアクセス層としてLWJGL v2/v3、AndroidまたはiOSを挙げている。AndroidではJava 11クラスファイルに対応するツールチェーンが必要で、例はAPI 30以上を対象とする。

## 実行条件

- エンジン成果物の実行要件はJava 11以上。添付READMEのmasterブランチをビルドする場合はGradle実行用にJDK 17以上が必要で、ビルドは必要に応じてEclipse Temurin JDK 25ツールチェーンを取得し、エンジンコードをJava 11向けにコンパイルする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、SDKはGitHubのjMonkeyEngine/sdk releasesから取得し、導入ガイドとチュートリアルは公式Wikiで確認する。ソースからビルドする場合はJDK 17以上を用意してJAVA_HOMEを設定し、リポジトリを取得してGradle wrapperでビルドする。masterは開発版のため、本番用途には安定版の利用を検討する。

## 変更履歴

- 2027-01-01: 初回登録
